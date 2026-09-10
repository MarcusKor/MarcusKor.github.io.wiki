```
CREATE OR REPLACE PROCEDURE pivot_split_column_group_gtt_cursor (
    p_table_name          IN  VARCHAR2,
    p_group_size          IN  NUMBER DEFAULT 10,
    p_group_no_in         IN  NUMBER DEFAULT 1,
    p_columns             IN  VARCHAR2 DEFAULT NULL,
    p_group_no_out        OUT NUMBER,
    p_total_rows          OUT NUMBER,
    p_group_rows          OUT NUMBER,
    p_cursor              OUT SYS_REFCURSOR
)
AS
    v_cols         VARCHAR2(4000);
    v_col_count    NUMBER;
    v_exists       NUMBER;
    v_start_row    NUMBER;
    v_end_row      NUMBER;
    v_sql_unpivot  CLOB;
    v_sql_insert   CLOB;
BEGIN
    --------------------------------------------------------------------
    -- 1) GTT 존재 여부 확인
    --------------------------------------------------------------------
    SELECT COUNT(*)
    INTO v_exists
    FROM user_tables
    WHERE table_name = 'PIVOT_SPLIT_GTT_COL';

    --------------------------------------------------------------------
    -- 2) GTT 자동 생성 (없으면 생성)
    --------------------------------------------------------------------
    IF v_exists = 0 THEN
        EXECUTE IMMEDIATE '
            CREATE GLOBAL TEMPORARY TABLE PIVOT_SPLIT_GTT_COL (
                rn NUMBER,
                col_name VARCHAR2(200),
                col_value VARCHAR2(4000)
            ) ON COMMIT PRESERVE ROWS
        ';
    END IF;

    --------------------------------------------------------------------
    -- 3) p_columns 처리
    --------------------------------------------------------------------
    IF p_columns IS NULL THEN
        SELECT LISTAGG(column_name, ',') WITHIN GROUP (ORDER BY column_id)
        INTO v_cols
        FROM user_tab_columns
        WHERE table_name = UPPER(p_table_name);

    ELSE
        IF TRIM(p_columns) IS NULL THEN
            RAISE_APPLICATION_ERROR(-20001, '지정된 컬럼이 없습니다.');
        END IF;

        SELECT COUNT(*)
        INTO v_col_count
        FROM user_tab_columns
        WHERE table_name = UPPER(p_table_name)
          AND column_name IN (
                SELECT REGEXP_SUBSTR(p_columns, '[^,]+', 1, LEVEL)
                FROM dual
                CONNECT BY REGEXP_SUBSTR(p_columns, '[^,]+', 1, LEVEL) IS NOT NULL
          );

        IF v_col_count = 0 THEN
            RAISE_APPLICATION_ERROR(-20002, '지정된 컬럼이 테이블에 존재하지 않습니다.');
        END IF;

        v_cols := p_columns;
    END IF;

    --------------------------------------------------------------------
    -- 4) UNPIVOT SQL 생성
    --------------------------------------------------------------------
    v_sql_unpivot := '
        SELECT ROWNUM rn, col_name, col_value
        FROM (
            SELECT *
            FROM ' || p_table_name || '
        )
        UNPIVOT (
            col_value FOR col_name IN (' || v_cols || ')
        )
    ';

    --------------------------------------------------------------------
    -- 5) 전체 row 수 계산
    --------------------------------------------------------------------
    EXECUTE IMMEDIATE '
        SELECT COUNT(*) FROM (' || v_sql_unpivot || ')
    ' INTO p_total_rows;

    --------------------------------------------------------------------
    -- 6) 묶음 번호 처리
    --------------------------------------------------------------------
    IF p_group_no_in IS NULL THEN
        IF p_total_rows > 0 THEN
            p_group_no_out := 1;
        ELSE
            p_group_no_out := NULL;
            p_group_rows   := 0;
            RETURN;
        END IF;
    ELSE
        p_group_no_out := p_group_no_in;
    END IF;

    --------------------------------------------------------------------
    -- 7) 묶음 범위 계산
    --------------------------------------------------------------------
    v_start_row := (p_group_no_out - 1) * p_group_size + 1;
    v_end_row   := p_group_no_out * p_group_size;

    --------------------------------------------------------------------
    -- 8) GTT 초기화
    --------------------------------------------------------------------
    EXECUTE IMMEDIATE 'TRUNCATE TABLE PIVOT_SPLIT_GTT_COL';

    --------------------------------------------------------------------
    -- 9) INSERT INTO GTT (분할된 UNPIVOT 결과)
    --------------------------------------------------------------------
    v_sql_insert := '
        INSERT INTO PIVOT_SPLIT_GTT_COL (rn, col_name, col_value)
        SELECT rn, col_name, col_value
        FROM (
            ' || v_sql_unpivot || '
        )
        WHERE rn BETWEEN ' || v_start_row || ' AND ' || v_end_row;

    EXECUTE IMMEDIATE v_sql_insert;

    --------------------------------------------------------------------
    -- 10) 묶음의 실제 행 수 반환
    --------------------------------------------------------------------
    EXECUTE IMMEDIATE 'SELECT COUNT(*) FROM PIVOT_SPLIT_GTT_COL'
        INTO p_group_rows;

    --------------------------------------------------------------------
    -- 11) CURSOR 반환
    --------------------------------------------------------------------
    OPEN p_cursor FOR 'SELECT * FROM PIVOT_SPLIT_GTT_COL';

END;
/
```
```
DECLARE
    v_group_no   NUMBER;
    v_total_rows NUMBER;
    v_group_rows NUMBER;
    v_cur        SYS_REFCURSOR;
BEGIN
    pivot_split_column_group_gtt_cursor(
        p_table_name   => 'MY_TABLE',
        p_group_size   => 5,
        p_group_no_in  => NULL,
        p_columns      => NULL,
        p_group_no_out => v_group_no,
        p_total_rows   => v_total_rows,
        p_group_rows   => v_group_rows,
        p_cursor       => v_cur
    );

    DBMS_OUTPUT.PUT_LINE('묶음 번호=' || v_group_no);
    DBMS_OUTPUT.PUT_LINE('묶음 행 수=' || v_group_rows);
END;
/
```