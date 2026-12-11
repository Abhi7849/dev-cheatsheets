# C Cheat Sheet

[← Back to index](README.md)

## Program skeleton
```c
#include <stdio.h>

int main() {
    printf("Hello\n");
    return 0;
}
```
Compile and run:
```bash
gcc main.c -o main
./main
```

## Variables and input/output
```c
int age = 20;
float marks = 9.23;
char grade = 'A';
char name[50];

printf("Age %d Marks %.2f Grade %c\n", age, marks, grade);
scanf("%d", &age);
scanf("%s", name);          // no & for char array
```

Format specifiers: `%d` int, `%f` float, `%lf` double, `%c` char, `%s` string, `%p` pointer.

## Conditions and loops
```c
if (age >= 18) {
    printf("adult\n");
} else {
    printf("minor\n");
}

for (int i = 0; i < 5; i++) {
    printf("%d ", i);
}

while (age > 0) {
    age--;
}
```

## Arrays
```c
int a[5] = {1, 2, 3, 4, 5};
printf("%d\n", a[0]);       // first element
int n = sizeof(a) / sizeof(a[0]);
```

## Pointers
```c
int x = 10;
int *p = &x;        // p stores address of x
printf("%d\n", *p); // 10 (value at address)
*p = 20;            // x becomes 20
```

## Strings (`#include <string.h>`)
```c
char s[50] = "hello";
strlen(s);              // 5
strcpy(s, "hi");
strcat(s, " there");
strcmp(s, "hi");        // 0 if equal
```

## Structures
```c
typedef struct {
    char name[50];
    int year;
} Publisher;

Publisher pub;
scanf("%s", pub.name);
scanf("%d", &pub.year);
```

## Dynamic memory (`#include <stdlib.h>`)
```c
int *a = malloc(n * sizeof(int));
if (a == NULL) {
    return 1;
}
// use a[0] ... a[n-1]
free(a);
```

## Common mistakes
- Forgetting `&` in `scanf("%d", &x)`.
- Using `=` instead of `==` in conditions.
- Array index out of range (`a[5]` when size is 5).
- Forgetting `free()` after `malloc()`.
- Missing semicolon `;` or closing brace `}`.
