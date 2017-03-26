Piko has 2 sector to begin with:
1. Indexes
2. Contents

## Indexes

Indexes will have `ceil(n/8)` byte depend on how many content (attributes) can be present in an object. For example if object user has 5 attribute then index will be first byte. If object book has 12 content, then indexes will be first byte and second byte.

Indexes represent 1 or 0 depend on content availability

## Contents

Content represent the actual value of index in specific length of byte based on content type. Byte must be present when actual value isn't zero/null/empty.