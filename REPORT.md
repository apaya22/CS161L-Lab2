Part 1:
![alt text](image.png)
![alt text](image-1.png)
|alu_op |instr_5_0 | A          | B          | zero | result     |
|-------|----------|------------|------------|------|------------|
| 2     | 36     | 4369     | 65535     | 0    | 4369     |
| 2     | 36     | 0     | 65535     | 1    | 0     |
| 2     | 37     | 4369     | 65535     | 0    | 65535     |
| 2     | 37     | 0     | 0     | 1    | 0     |
| 2     | 32     | 1     | 65535     | 0    | 65536    |
| 2     | 32     | 4369     | 65535     | 0    | 69904    |
| 2     | 32     | 1     | -1 | 1    | 0     |
| 2     | 32     | 1     | -2 | 0    | -1 |
| 2     | 34     | 1     | -1 | 0    | 2     |
| 2     | 34     | -1 | 1     | 0    | -2 |
| 2     | 34     | -1 | -1 | 1    | 0     |
| 2     | 34     | 1     | 1     | 1    | 0     |
| 2     | 42     | 2     | 2     | 1    | 0     |
| 2     | 42     | 2     | 1     | 1    | 0     |
| 2     | 42     | 1     | 2     | 0    | 1     |
| 2     | 42     | -1 | 1     | 0    | 1     |
| 2     | 42     | 1     | -1  | 1    | 0     |
| 2     | 39     | 4369     | 65535     | 0    | -65536 |
| 2     | 39     | 0     | 0     | 0    | -1 |
| 0     | 39     | 1     | 65535     | 0    | 65536    |
| 1     | 42     | 65535     | 1     | 0    | 65534     |
| 1     | 36     | 1     | 1     | 1    | 0     |

Part 2: 
The only issue I faced while completing this lab was accidentally redefining the alu_control case in alu.v. I thought I was supposed to redefine each alu control in its own case bracket, but quickly realized this wasn't needed at all. I also had a bit of trouble trying to figure out how to use the $signed operation, but after playing around with it, I was able to use it successfully. 