# EX-NO-12-ELGAMAL-ALGORITHM

### Name: M.Vetrivel
### Register Number: 212225040487
### Date: 02-12-2026

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```
#include <stdio.h>

int power(int a, int b, int p)
{
    int res = 1;
    a = a % p;

    while (b > 0)
    {
        res = (res * a) % p;
        b--;
    }

    return res;
}

int main()
{
    int p, g, x, k, m;
    int y, c1, c2, s, decrypted;

    printf("Enter prime number p: ");
    scanf("%d", &p);

    printf("Enter primitive root g: ");
    scanf("%d", &g);

    printf("Enter private key x: ");
    scanf("%d", &x);

    printf("Enter message m: ");
    scanf("%d", &m);

    printf("Enter random key k: ");
    scanf("%d", &k);

    // Key Generation
    y = power(g, x, p);

    // Encryption
    c1 = power(g, k, p);
    s = power(y, k, p);
    c2 = (m * s) % p;

    // Decryption
    s = power(c1, x, p);

    int inverse = 1;
    while ((s * inverse) % p != 1)
        inverse++;

    decrypted = (c2 * inverse) % p;

    printf("\nPublic Key: (%d, %d, %d)", p, g, y);
    printf("\nPrivate Key: %d", x);

    printf("\nEncrypted Message: (%d, %d)", c1, c2);
    printf("\nDecrypted Message: %d\n", decrypted);

    return 0;
}
```


## Output:
<img width="737" height="330" alt="Screenshot 2026-12-02 140601" src="https://github.com/user-attachments/assets/f256195b-055c-4b21-a344-80e9eecb9cef" />



## Result:
The program is executed successfully.
