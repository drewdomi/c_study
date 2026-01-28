# ft_atoi: How It Works

## Critical Assessment

The implementation strictly follows the classical approach to `atoi` in C, adhering to expected behavior:
- Handles ASCII whitespace, sign, and digit parsing with zero outside dependencies.
- Security: No buffer overflows, integer under/overflow remains unhandled (as with the original standard); mitigate only if required by project guidelines.
- Scalability: For parsing _very_ large numbers or wide chars, adaptations are required. This is sufficient for most C89/C99 code targeting standard input.

## Logic Flow, Step-by-Step

1. **Skip Leading Whitespace:**
   The code increments the index (`i++`) for any character that is a space `' '` or falls within the ASCII range 9-13 (tab, newline, etc.).

2. **Check Optional Sign:**
   If a `'+'` or `'-'` is present, it sets `sign` to `-1` for negative numbers and then advances the index. If not, the default is positive.

3. **Parse Digits Only:**
   While current character is `'0'` to `'9'`, multiply `num` by 10 and add numeric value (`str[i] - '0'`). This accumulates the result as an integer.

4. **Return Final Value:**
   Multiply the resulting number by its sign (`sign * num`). Stops conversion at the first non-digit character.

## No Non-Standard Calls

- No calls to `<stdlib.h>` or any libc function except for `printf` (for output).
- Pure pointer arithmetic and ASCII math, making it portable and predictable.

## Example

Input: `" \t\n -42xyz"`
Process:
- Skips whitespace (`' '`, `'\t'`, `'\n'`)
- Sees `'-'` → `sign = -1`
- Reads `'4'`, then `'2'` → `num = 42`
- Stops at `'x'` (first non-digit)
- Returns: `-42`

---

## Explanation of Digit Accumulation: `num = 10 * num + (str[i] - '0');`

### Step-by-Step Example: Input `"247"`

#### State Tracking

- Initial: `num = 0`, `i = 0`, `str = "247"`

##### 1st Iteration
- `str[i] = '2'`
- `'2' - '0' = 2`
- `num = 10 * 0 + 2 = 2`
- Update: `num = 2`

##### 2nd Iteration
- `i = 1`, `str[i] = '4'`
- `'4' - '0' = 4`
- `num = 10 * 2 + 4 = 24`
- Update: `num = 24`

##### 3rd Iteration
- `i = 2`, `str[i] = '7'`
- `'7' - '0' = 7`
- `num = 10 * 24 + 7 = 247`
- Update: `num = 247`

##### Loop Exit
- Next: `str[i] == '\0'` → loop stops.

**Why it works:** Multiplying by 10 ensures each digit shifts left by a decimal place before the next is added. Subtracting `'0'` converts the ASCII character to a real integer value.

#### Focus on `num = 24 → 247`

- Before: `num = 24`, reading digit `'7'`
- Computation: `10 * 24 = 240`
- Add `'7' - '0' = 7` → `240 + 7 = 247`
- After: `num = 247`

**This step concatenates '7' onto the end of '24', giving '247' as intended.**

---

## Validation for Success

**Compile & Test:**
```sh
gcc main_ft_atoi.c -o main_ft_atoi && ./main_ft_atoi
```
Expected outputs for test cases:
- `"   -3333"` → `-3333`
- `"+42"`     → `42`
- `"   123abc"` → `123`

### Additional Verification Code

To step through digit-by-digit:
```c
#include <stdio.h>
int main() {
    char *str = "247";
    int num = 0;
    int i = 0;
    while(str[i] >= '0' && str[i] <= '9') {
        printf("Before: num=%d, str[%d]='%c'\n", num, i, str[i]);
        num = 10 * num + (str[i] - '0');
        printf("After:  num=%d\n\n", num);
        i++;
    }
    printf("Final result: %d\n", num);
    return 0;
}
```

---

## Official Documentation

- [man atoi(3)](https://man7.org/linux/man-pages/man3/atoi.3.html)
- [cppreference.com: atoi](https://en.cppreference.com/w/c/string/byte/atoi)

---

**Action Plan:**
Run additional tests with corner cases (only whitespace, empty string, only signs, boundary digits). Adjust only if these are project requirements.