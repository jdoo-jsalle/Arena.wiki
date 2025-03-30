## Commands list for a robot program 

**Affect (key, value)**
Affect for the robot the "value" to variable "key".
Store it in DataBoard

**Avancer (args, args)**
first arg for X et second for Y,
with value possible 
 - integer
 - $<data> => get value from dataBoard.
 - Rand[x] => give integer value in  -X to X
 - JS:"Clause" => Clause is javascript affectation : e.g : depla*-1 => replace depla found in DataBoard.

**If (cond) 
    Listinstruction
else
    Listinstruction
endif**

where Cond : is condition in javascript syntax. Replace value by variable found in DataBoard : 

e.g : data > 1 && machin < 2

- Affect (data,10)
- Affect (machin,20)

decode condition : 10 > 1 && 20 < 2 => condition is false. 

**Tir (arg1, arg2)**

fire a ball in direction : arg1, arg2

**Invisible ()**

- Put the robot invisible
- Robot lost invisibility when is done a movement.







