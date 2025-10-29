# Mpmc_skill1

# Skill assessment - 1

## AIM
Write an assembly language program in 8051 to find the largest number from a given set of N numbers stored in memory. Display the result in AL register.

## APPARATUS REQUIRED
- Personal Computer  
- Keil µVision Software  

## PROGRAM


```
ORG 0000H
MOV R0, #30H
MOV R1, #05H
MOV A, @R0
INC R0
DEC R1
LOOP: MOV B, @R0
      CJNE A, B, CHECK
      SJMP NEXT
CHECK: JNC NEXT     
       MOV A, B     
NEXT: INC R0
      DJNZ R1, LOOP
MOV P1, A           
HERE: SJMP HERE
END
```

### OUTPUT:

![WhatsApp Image 2025-10-29 at 11 09 16_82d44ed7](https://github.com/user-attachments/assets/ba7d7b4e-9fb8-4cec-827a-b7d37649d1ad)


### RESULT:
Thus the largest number from a given set of N numbers stored in memory and displayed the result in AL register.
