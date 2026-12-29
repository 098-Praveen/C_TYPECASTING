TYPE CONVERSION:

data type of one operaand is converted into data type of another operand is called type conversion.

IMPLICIT CONVERSION:
conversions are done by the compiler according to predefined rules of c language.

AUTOMOATIC TYPE CONVERSION AND TYPE CONVERSION IN ASSIGNMENT:

IN AUTOMATIC WE HAVE TWO CONVERSION ONE IS AUTOMATIC UNARY AND BINARY.

AUTOMATIC UNARY IS ALL OPERANDS OF TYPE CHAR AND SHORT ARE CONVERTED TO INT BEFORE ANY OPERATION-- UNARY.

LONG DOUBLE --- HIGHEST RANK

DOUBLE

FLOAT 

LONG INT

INT 

CHAR , SHORT INT -- LOWEST RANK

RULES EXCEPT THIS ALL WILL BE SAME  -- THIS IS FOR BINARY CONVERSIONS.
1). IF ONE OPERAND IS UNSIGNED LONG INT, THEN OTHER WILL BE CONVERTED TO UNSIGNED LONG INT AND THE RESULT WILL BE UNSIGNED LONG INT.

2). IF ONE OPERAND IS LONG INT AND OTHER IS UNSIGNED INT
I) IF LONG INT CAN REPRESENT ALL THE VALUES OF AN UNSIGNED INT, THEN UNSIGNED INT WILL BE CONVERTED TO LONG INT AND THE RESULT
WILL BE LONG INT.
II).ELSE BOTH THE OPERANDS WILL BE CONVERTED TO UNSIGNED LONG INT AND THE RESULT WILL BE UNSIGNED LONG INT.


WHAT IS PROMOTION OF DATA TYPE:

operands with a lower rank will be converted to the type of higher rank operand. this is callled promotion of data type.

TYPE CONVERSION IN ASSIGNEMENT:

SOME CONSEQUENCES OF THESE PROMOTIONS AND DEMOTIONS ARE:
1. some high order bits may be dropped when long is converted to int, or int is converted to short int or char.
2. fractional part will be truncated during conversion of float to int 
3. when signed type os changed to unsigned type the sign may be dropped
4. when double type is converted to float type, digits are round off.
5.when an int is converted to float, or float to double there will be no increase in accuracy or precision.

#include<stdio.h>
int main()
{
    char c1,c2;
    int i1,i2;
    float f1,f2;
    c1='H';
    i1=80.56;
    f1=12.6;
    c2=i1;
    i2=f1;

  printf("c2=%c, i2=%d\n",c2,i2);
    f2=i1;
    i2=c1;

  printf("f2=%.2f,i2=%d\n",f2,i2);
  return 0;
}
EXPLICIT TYPE CONVERSIONS:
  in some situations where implicit conversions may not slove our purpose, for example:

  float =z;
  int x=20, y=3;
  z=x/y;

  here z must be 6.66 but it is 6.000000 for this reason we have explicit type conversion.

  in this conversion we use cast operator.
    IT IS A UNARY OPERATOR THAT IS USED FOR CONVERTING AN EXPRESSION TO A PARTICULAR DATA TYPE TEMPORARILY.

  SYNTAX:
  (datatype)expression;

HERE DATA TYPE ALONG WITH THE PARANTHESIS IS CALLED THE CAST OPERATOR.

WHY DO WE USE TYPE CASTING?

get accurate results
avoid data loss
convert one datatype into another.

WHAT HAPPENS WHEN FLOATA IS CONVERTED TO INT?

decimal part is removed

WHAT IS WIDENING CONVERSION?

converting smaller datatype to bigger datatype
WHAT IS NARROWING CONVERSION?

converting bigger datatype to samller datatype.

DOES TYPE CASTING PERMANENTLY CHANGE THE VARIABLE DATATYPE?

it changes datatype temporarily for that expression only.


#include <stdio.h>

int main() {
    int a = 5;
float b = 2;

printf("%f", a / b);

    return 0;
}
we can give just b in printf it treated as float







