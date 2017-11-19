# Main format
## Data type
| Type                | Description                 |
| ------------------- | --------------------------- |
| std::string / char* | [ASCII](https://fr.wikipedia.org/wiki/American_Standard_Code_for_Information_Interchange) characters terminate by `\0` |
| unsigned long int   | Unsigned integer of 4 bytes |

## Format
| Header entry     | NULL entry       | Data             |
| ---------------- | ---------------- | ---------------- |
| More information | More information | More information |
### Header Entry
| Data name        | Type                | Description                  |
| ---------------- | ------------------- | ---------------------------- |
| filepath         | std::string / char* | Is the relative path of file |
| packingMethod    | unsigned long int   | Packing method identifier    |
| originalSize     | unsigned long int   | Packing method identifier    |
| originalSize     | unsigned long int   | Packing method identifier    |
| originalSize     | unsigned long int   | Packing method identifier    |

#### Packing method

### NULL entry
NULL entry sinificate the end of header entries
### Data

_Source : https://community.bistudio.com/wiki/PBO_File_Format_