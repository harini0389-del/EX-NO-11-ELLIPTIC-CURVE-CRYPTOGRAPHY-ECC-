# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```
#include <stdio.h>

#define P 17
#define A 2

struct Point
{
    int x, y;
};

int mod(int n)
{
    return (n % P + P) % P;
}

int inverse(int n)
{
    for(int i = 1; i < P; i++)
        if(mod(n * i) == 1)
            return i;
    return -1;
}

struct Point add(struct Point p1, struct Point p2)
{
    int m, x3, y3;

    if(p1.x == -1) return p2;
    if(p2.x == -1) return p1;

    if(p1.x == p2.x && mod(p1.y + p2.y) == 0)
        return (struct Point){-1, -1};

    if(p1.x == p2.x && p1.y == p2.y)
        m = mod((3 * p1.x * p1.x + A) *
                inverse(2 * p1.y));
    else
        m = mod((p2.y - p1.y) *
                inverse(p2.x - p1.x));

    x3 = mod(m * m - p1.x - p2.x);
    y3 = mod(m * (p1.x - x3) - p1.y);

    return (struct Point){x3, y3};
}

struct Point multiply(int k, struct Point g)
{
    struct Point r = {-1, -1};

    while(k > 0)
    {
        if(k % 2)
            r = add(r, g);

        g = add(g, g);
        k /= 2;
    }

    return r;
}

int main()
{
    struct Point G = {5, 1};
    int d;

    printf("Base Point: (%d, %d)\n", G.x, G.y);

    printf("Enter private key: ");
    scanf("%d", &d);

    struct Point Q = multiply(d, G);

    printf("Public Key: (%d, %d)\n", Q.x, Q.y);

    return 0;
}
```
## Output:
```
Base Point: (5, 1)
Enter private key: 3
Public Key: (10, 6)

```
<img width="415" height="242" alt="image" src="https://github.com/user-attachments/assets/42d08f10-4261-44b5-a2e1-4c7c54a2d4fd" />

## Result:
The program is executed successfully

