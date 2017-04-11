On this page I would like to detail what data is kept in memory while the Gridcoin node is running. Feel free to contribute.

For every variable I would like to have:
- name and location of declaration
- whether it is a table/array/map
- reason of existence and usage
- array index datatype
- estimated number of entries
- content datatype
- fields and their description
- origin (DPOR, PoS, bitcoin)

Name | File | Key datatype | est. Entries | Content datatype
---- | ---- | ------------ | ------------ | ----------------
[mvMagnitudes](#mvmagnitudes) | main.cpp | CPID as hex string | all researchers | [[StructCPID]]
[mapBlockIndex](#mapblockindex) | main.cpp | uint256 block hash | all blocks | [[CBlockIndex]] ptr
Content Cell  | Content Cell |Content Cell  | Content Cell | Content Cell

## mvMagnitudes

...description, use of this table, used/unused field descriptions