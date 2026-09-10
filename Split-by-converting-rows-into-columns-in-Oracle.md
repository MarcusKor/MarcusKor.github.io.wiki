'''
CREATE OR REPLACE PROCEDURE pivot_split_table_group_gtt_cursor (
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
    v_sql_select   CLOB;
    v_sql_insert   CLOB;
    v_cols         VARCHAR2(4000);
    v_col_count    NUMBER;
    v_start_row    NUMBER;
    v_end_row      NUMBER;
    v_exists       NUMBER;
BEGIN
    --------------------------------------------------------------------
    -- 1) GTT 존재 여부 확인
    --------------------------------------------------------------------
    SELECT COUNT(*)
    INTO v_exists
    FROM user_tables
    WHERE table_name = 'PIVOT_SPLIT_GTT';

    --------------------------------------------------------------------
    -- 2) GTT 자동 생성 (없으면 생성)
    --------------------------------------------------------------------
    IF v_exists = 0 THEN
        EXECUTE IMMEDIATE '
            CREATE GLOBAL TEMPORARY TABLE PIVOT_SPLIT_GTT (
                rn NUMBER
            ) ON COMMIT PRESERVE ROWS
        ';
    END IF;

    --------------------------------------------------------------------
    -- 3) 전체 행 수 조회
    --------------------------------------------------------------------
    EXECUTE IMMEDIATE 'SELECT COUNT(*) FROM ' || p_table_name
        INTO p_total_rows;

    --------------------------------------------------------------------
    -- 4) 묶음 번호 처리 (NULL → 1)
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
    -- 5) p_columns 처리
    --------------------------------------------------------------------
    IF p_columns IS NULL THEN
        -- 전체 컬럼 자동 감지
        SELECT LISTAGG(column_name, ',') WITHIN GROUP (ORDER BY column_id)
        INTO v_cols
        FROM user_tab_columns
        WHERE table_name = UPPER(p_table_name);

    ELSE
        -- 공백 또는 빈 문자열이면 오류
        IF TRIM(p_columns) IS NULL THEN
            RAISE_APPLICATION_ERROR(-20001, '지정된 컬럼이 없습니다.');
        END IF;

        -- 지정된 컬럼 존재 여부 확인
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
    -- 6) 묶음 범위 계산
    --------------------------------------------------------------------
    v_start_row := (p_group_no_out - 1) * p_group_size + 1;
    v_end_row   := p_group_no_out * p_group_size;

    --------------------------------------------------------------------
    -- 7) GTT 초기화
    --------------------------------------------------------------------
    EXECUTE IMMEDIATE 'TRUNCATE TABLE PIVOT_SPLIT_GTT';

    --------------------------------------------------------------------
    -- 8) SELECT SQL 생성
    --------------------------------------------------------------------
    v_sql_select := '
        SELECT rn, ' || v_cols || '
        FROM (
            SELECT t.*, ROWNUM rn
            FROM ' || p_table_name || ' t
            WHERE ROWNUM <= ' || v_end_row || '
        )
        WHERE rn >= ' || v_start_row;

    --------------------------------------------------------------------
    -- 9) INSERT INTO GTT
    --------------------------------------------------------------------
    v_sql_insert := '
        INSERT INTO PIVOT_SPLIT_GTT (rn, ' || v_cols || ')
        ' || v_sql_select;

    EXECUTE IMMEDIATE v_sql_insert;

    --------------------------------------------------------------------
    -- 10) 묶음의 실제 행 수 반환
    --------------------------------------------------------------------
    EXECUTE IMMEDIATE 'SELECT COUNT(*) FROM PIVOT_SPLIT_GTT'
        INTO p_group_rows;

    --------------------------------------------------------------------
    -- 11) CURSOR 반환
    --------------------------------------------------------------------
    OPEN p_cursor FOR 'SELECT * FROM PIVOT_SPLIT_GTT';

END;
/
'''
'''
DECLARE
    v_group_no   NUMBER;
    v_total_rows NUMBER;
    v_group_rows NUMBER;
    v_cur        SYS_REFCURSOR;
BEGIN
    pivot_split_table_group_gtt_cursor(
        p_table_name   => 'MY_TABLE',
        p_group_size   => 10,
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
'''
'''
DECLARE
    v_cur SYS_REFCURSOR;
    v_id NUMBER;
    v_name VARCHAR2(100);
BEGIN
    pivot_split_table_group_gtt_cursor(
        p_table_name   => 'MY_TABLE',
        p_group_size   => 10,
        p_group_no_in  => 1,
        p_columns      => 'ID, NAME',
        p_group_no_out => :gno,
        p_total_rows   => :tot,
        p_group_rows   => :rows,
        p_cursor       => v_cur
    );

    LOOP
        FETCH v_cur INTO v_id, v_name;
        EXIT WHEN v_cur%NOTFOUND;
        DBMS_OUTPUT.PUT_LINE('ID=' || v_id || ', NAME=' || v_name);
    END LOOP;
END;
/
'''