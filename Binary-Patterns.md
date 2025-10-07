This is the [ImHex](https://github.com/WerWolv/ImHex) binary patterns to help devs understand the binary layout of the pak file format.

## Chrome/Chromium V5
```c
struct PakHeaderV5 {
    u32 version;
    u8 encoding;
    u8 _padding[3];
    u16 resource_count;
    u16 alias_count;
};
struct PakEntry {
    u16 resource_id;
    u32 offset;
};
struct PakAlias {
    u16 resource_id;
    u16 entry_index;
};
PakHeaderV5 header @ 0x00;
PakEntry entries[header.resource_count] @ sizeof(header);
PakAlias aliases[header.alias_count] @ sizeof(header) + sizeof(entries);
```

## Chrome/Chromium V4
```c
struct PakHeaderV4 {
    u32 version;
    u32 resource_count;
    u8 encoding;
};
struct PakEntry {
    u16 resource_id;
    u32 offset;
};

PakHeaderV4 header @ 0x00;
PakEntry entries[header.resource_count] @ sizeof(header);
```

## MS Edge Private v5

```c
struct PakHeaderV5Edge {
    u32 version;
    u8 encoding;
    u8 _padding[3];
    u32 resource_count;
    u32 alias_count;
};
struct PakEntryEdge {
    u32 resource_id;
    u32 offset;
};
struct PakAliasEdge {
    u32 resource_id;
    u32 entry_index;
};
PakHeaderV5Edge header @ 0x00;
PakEntryEdge entries[header.resource_count] @ sizeof(header);
PakAliasEdge aliases[header.alias_count] @ sizeof(header) + sizeof(entries);
```
