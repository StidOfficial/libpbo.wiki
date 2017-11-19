# Data type
| Type                | Description                 |
| ------------------- | --------------------------- |
| std::string / char* | [ASCII](https://fr.wikipedia.org/wiki/American_Standard_Code_for_Information_Interchange) characters terminate by `\0` |
| unsigned long int   | Unsigned integer of 4 bytes |

# Format
| Header entry                      | Header NULL entry                | Data                      |
| --------------------------------- | -------------------------------- | ------------------------- |
| [More information](#header-entry) | [More information](#null-entry)  | [More information](#data) |
## Header entry
| Data name        | Type                | Description                                     |
| ---------------- | ------------------- | ----------------------------------------------- |
| filepath         | std::string / char* | Is the relative path of file                    |
| packingMethod    | unsigned long int   | [Packing method](#packing-method) identifier    |
| originalSize     | unsigned long int   | Original size of packed file                    |
| reserved         | unsigned long int   | Undocumented                                    |
| timestamp        | unsigned long int   | [UNIX Timestamp](https://en.wikipedia.org/wiki/Unix_time) of last write date of file |
| dataSize         | unsigned long int   | The size of data block after header entries     |

After `dataSize`, if `packingMethod` is equal to 0x56657273. That is the data block of [product entry](#product-entry).

### Product entry

| Data name      | Type                | Description                                |
| -------------- | ------------------- | ------------------------------------------ |
| entryName      | std::string / char* | By default is `prefix`                     |
| productName    | std::string / char* | By default is addon path or pbo file name  |
| productVersion | std::string / char* | By default is `product` followed by addition informations ex: `Arma 3`, `version`, `119456` |
| ...            | std::string / char* | Additionnal informations                   |

it's terminalted by NULL std::string / char* (`\0`).

### Packing method
| Method     | Description                    |
| ---------- | ------------------------------ |
| 0x00000000 | Uncompressed data file         |
| 0x43707273 | Packed or compressed data file |
| 0x56657273 | Product entry                  |

### NULL entry
NULL entry means that is the end of header entries

| Data name        | Value      |
| ---------------- | ---------- |
| filepath         | 0x0 = `\0` |
| packingMethod    | 0x0        |
| originalSize     | 0x0        |
| reserved         | 0x0        |
| timestamp        | 0x0        |
| dataSize         | 0x0        |

## Data
It's contiguous data of entries

| Data entry | Description       |
| ---------- | ----------------- |
| Data 1     | Data of entry 1   |
| Data 2     | Data of entry 2   |
| ...        | Data of entry ... |

_Source : https://community.bistudio.com/wiki/PBO_File_Format_