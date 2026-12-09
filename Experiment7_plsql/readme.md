## PROGRAMS AND EXPECTED OUTPUT

### 1. Greatest of Two Numbers

```sql
SET SERVEROUTPUT ON

DECLARE
    a NUMBER := 45;
    b NUMBER := 80;
BEGIN
    IF a > b THEN
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || a);
    ELSIF b > a THEN
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || b);
    ELSE
        DBMS_OUTPUT.PUT_LINE('Both numbers are equal: ' || a);
    END IF;
END;
/
```

**Expected output**

```text
Greater number is: 80
```
<img width="328" height="185" alt="image" src="https://github.com/user-attachments/assets/27c1acb3-4a62-409e-9594-7302085ae00b" />

### 2. Sum of the First N Natural Numbers

```sql
SET SERVEROUTPUT ON

DECLARE
    n PLS_INTEGER := 10;
    i PLS_INTEGER := 1;
    total NUMBER := 0;
BEGIN
    WHILE i <= n LOOP
        total := total + i;
        i := i + 1;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE(
        'Sum of first ' || n || ' natural numbers is: ' || total
    );
END;
/
```

**Expected output**

```text
Sum of first 10 natural numbers is: 55
```
<img width="228" height="177" alt="image" src="https://github.com/user-attachments/assets/1ddd9957-1a26-4dfb-972a-3e2fa4e95a3f" />

### 3. Fibonacci Series

```sql
SET SERVEROUTPUT ON

DECLARE
    n PLS_INTEGER := 7;
    current_term NUMBER := 0;
    next_term NUMBER := 1;
    following_term NUMBER;
    sequence_text VARCHAR2(32767);
BEGIN
    FOR i IN 1 .. n LOOP
        IF i > 1 THEN
            sequence_text := sequence_text || ', ';
        END IF;

        sequence_text := sequence_text || current_term;
        following_term := current_term + next_term;
        current_term := next_term;
        next_term := following_term;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('n = ' || n);
    DBMS_OUTPUT.PUT_LINE('Fibonacci sequence: ' || sequence_text);
END;
/
```

**Expected output**

```text
n = 7
Fibonacci sequence: 0, 1, 1, 2, 3, 5, 8
```
<img width="323" height="161" alt="image" src="https://github.com/user-attachments/assets/ad81f50a-150f-48fa-bbec-692da304d599" />

### 4. Reverse a Number

```sql
SET SERVEROUTPUT ON

DECLARE
    n NUMBER := 1535;
    remaining NUMBER := ABS(n);
    reversed NUMBER := 0;
BEGIN
    WHILE remaining > 0 LOOP
        reversed := reversed * 10 + MOD(remaining, 10);
        remaining := TRUNC(remaining / 10);
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('n = ' || n);
    DBMS_OUTPUT.PUT_LINE('Reversed number is ' || (SIGN(n) * reversed));
END;
/
```

**Expected output**

```text
n = 1535
Reversed number is 5351
```
<img width="342" height="126" alt="image" src="https://github.com/user-attachments/assets/98cda960-3f25-4cf0-8fcc-ff9d5dea5b9a" />

### 5. Largest of Three Numbers

```sql
SET SERVEROUTPUT ON

DECLARE
    a NUMBER := 10;
    b NUMBER := 9;
    c NUMBER := 15;
    largest NUMBER;
BEGIN
    IF a >= b AND a >= c THEN
        largest := a;
    ELSIF b >= c THEN
        largest := b;
    ELSE
        largest := c;
    END IF;

    DBMS_OUTPUT.PUT_LINE('a = ' || a || ', b = ' || b || ', c = ' || c);
    DBMS_OUTPUT.PUT_LINE('Largest of three numbers is ' || largest);
END;
/
```

**Expected output**

```text
a = 10, b = 9, c = 15
Largest of three numbers is 15
```
<img width="332" height="115" alt="image" src="https://github.com/user-attachments/assets/32296d17-0e3d-49da-9a5c-5d86a5349a40" />

