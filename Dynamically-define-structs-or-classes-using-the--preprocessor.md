Most software development toolkits and classic development tools use preprocessor macros as dynamic generation tools to implement user-defined objects. These macros and tools significantly reduce the work involved in code generation, modification, interoperability, and refactoring for programs.

```
#include <iostream>
#include <string>
#include <vector>
#include <cstring>
#include <cstdint>

template <typename T>
void serialize_member(std::vector<uint8_t>& buffer, const T& value) {
    const uint8_t* ptr = reinterpret_cast<const uint8_t*>(&value);
    buffer.insert(buffer.end(), ptr, ptr + sizeof(T));
}

void serialize_member(std::vector<uint8_t>& buffer, const std::string& value) {
    uint32_t length = static_cast<uint32_t>(value.size());
    serialize_member(buffer, length);

    const uint8_t* ptr = reinterpret_cast<const uint8_t*>(value.data());
    buffer.insert(buffer.end(), ptr, ptr + length);
}

template <typename T>
void deserialize_member(const std::vector<uint8_t>& buffer, size_t& offset, T& value) {
    std::memcpy(&value, buffer.data() + offset, sizeof(T));
    offset += sizeof(T);
}

void deserialize_member(const std::vector<uint8_t>& buffer, size_t& offset, std::string& value) {
    uint32_t length;
    deserialize_member(buffer, offset, length);

    value.assign(reinterpret_cast<const char*>(buffer.data() + offset), length);
    offset += length;
}

#define ACTION_STRUCT_DECLARE(type, name, value) type name = value;

#define ACTION_STRUCT_GETTER_SETTER(type, name, value) \
    type get_##name() const { return name; } \
    void set_##name(const type& val) { name = val; }

#define ACTION_CLASS_DECLARE(access, type, name, value) \
    access: \
        type name = value;

#define ACTION_CLASS_GETTER_SETTER(access, type, name, value) \
    access: \
        type get_##name() const { return name; } \
        void set_##name(const type& val) { name = val; }

#define ACTION_STRUCT_SERIALIZE(type, name, value) serialize_member(buffer, name);

#define ACTION_STRUCT_DESERIALIZE(type, name, value) deserialize_member(buffer, offset, name);

#define ACTION_CLASS_SERIALIZE(access, type, name, value) serialize_member(buffer, name);

#define ACTION_CLASS_DESERIALIZE(access, type, name, value) deserialize_member(buffer, offset, name);

#define ACTION_STRUCTURE_PRINT(type, name, value) \
    std::cout << "  [" << #type << "] " << #name << " : " << name << '\n';

#define ACTION_CLASS_PRINT(access, type, name, value) \
    std::cout << "  [" << #access << "] [" << #type << "] " << #name << " : " << name << '\n';

#define DEFINE_STRUCT(StructName, MembersMacro) \
struct StructName { \
    MembersMacro(ACTION_STRUCT_DECLARE) \
    MembersMacro(ACTION_STRUCT_GETTER_SETTER) \
\
    void serialize(std::vector<uint8_t>& buffer) const { \
        MembersMacro(ACTION_STRUCT_SERIALIZE) \
    } \
\
    void deserialize(const std::vector<uint8_t>& buffer, size_t& offset) { \
        MembersMacro(ACTION_STRUCT_DESERIALIZE) \
    } \
\
    void print() const { \
        std::cout << "=== " << #StructName << " Info ===\n"; \
        MembersMacro(ACTION_STRUCTURE_PRINT) \
        std::cout << "=========================\n\n"; \
    } \
};

#define DEFINE_CLASS(ClassName, MembersMacro) \
class ClassName { \
    MembersMacro(ACTION_CLASS_DECLARE) \
    MembersMacro(ACTION_CLASS_GETTER_SETTER) \
\
public: \
    void serialize(std::vector<uint8_t>& buffer) const { \
        MembersMacro(ACTION_CLASS_SERIALIZE) \
    } \
\
    void deserialize(const std::vector<uint8_t>& buffer, size_t& offset) { \
        MembersMacro(ACTION_CLASS_DESERIALIZE) \
    } \
\
    void print() const { \
        std::cout << "=== " << #ClassName << " Info ===\n"; \
        MembersMacro(ACTION_CLASS_PRINT) \
        std::cout << "=========================\n\n"; \
    } \
};

#define CHARACTER_MEMBERS(OP) \
    OP(std::string, name, "Optimus prime") \
    OP(int, level, 1) \
    OP(int, gold, 500) \
    OP(bool, isAlive, true)

DEFINE_STRUCT(Character, CHARACTER_MEMBERS)

#define PLAYER_MEMBERS(OP) \
    OP(private,   std::string, name, "Hero") \
    OP(private,   int,         hp,   100) \
    OP(protected, double,      speed, 2.5) \
    OP(public,    int,         gold, 500)

DEFINE_CLASS(Player, PLAYER_MEMBERS)

int main()
{
    Character myHero;
    myHero.print();

    myHero.level = 5;
    myHero.gold = 3000;
    myHero.name = "Optimus prime (Level Up)";
    myHero.print();

    std::vector<uint8_t> networkBuffer;
    myHero.set_name("Droid");
    myHero.set_gold(100);
    myHero.serialize(networkBuffer);
    std::cout << "\nSerialized Buffer: " << networkBuffer.size() << " bytes\n";

    std::cout << "\nDeserializing...\n";
    Character droid;
    size_t readOffset = 0;
    droid.deserialize(networkBuffer, readOffset);
    droid.print();

    Player p1;
    p1.print();
    p1.set_gold(9000);

    std::cout << "... Take the gold ...\n\n";
    p1.print();

    networkBuffer.clear();
    p1.set_gold(1000);
    p1.serialize(networkBuffer);
    std::cout << "\nSerialized Buffer: " << networkBuffer.size() << " bytes\n";

    std::cout << "\nDeserializing...\n";
    Player p2;
    readOffset = 0;
    p2.deserialize(networkBuffer, readOffset);
    p2.print();
    return 0;
}
```