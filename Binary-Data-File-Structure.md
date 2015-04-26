# Structures

## Single System Format

### Header
The size of the header of a binary data is consists of a 4-byte integer representing the total amount unique flights. There is X flight headers following the total, which X represents. Each flight header is 24 bytes in size.

0 | 4 bytes | The amount of unique flights

### Flight Header

0 | 4 bytes | Flight Identifier

4 | 4 bytes | Count of Records for Flight

8 | 8 bytes | Start Date & Time

16 | 8 bytes | End Date & Time

## Multiple System Format

Currently being designed