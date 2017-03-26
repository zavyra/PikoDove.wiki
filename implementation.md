## Write to Piko Data Format

1. Sort all attributes based on type using following order:
    1. boolean
    2. byte
    3. short
    4. long
    5. char
    6. float
    7. double
    8. String (fixed length)
    9. String (dynamic string)
2. Calculate indexes bytes based on total attributes
3. Loop all sorted attributes
4. If value not null/empty/zero then set index as 1 (by bit)
5. Append actual value after indexes
6. Done!

## Read from Piko Data Format
1. Read indexes bytes based on documentation
2. Loop through indexes (by bit)
3. If value is 1, then this index has actual value
4. If value is 0, then this index is null/empty/zero
5. Finish loop when current index already reach total attributes / last index
6. Done!