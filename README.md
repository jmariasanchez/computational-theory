# Assesment for Computational Theory

> 



## Problems

Complete all problems below in your `problems.ipynb` notebook.
Your notebook should tell a story, using Markdown cells to explain your thinking and code cells to perform the technical tasks.
Your notebook must also run from top to bottom on a standard machine in three minutes or less.

The following problems are based on the [Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4).


### Problem 0: GitHub Issues

Create GitHub Issues for the following problems, either using one issue per problem or breaking problems down into appropriate sub-issues.

Use the issues to track your progress.
Comment on your progress as you work and close each issue when you consider the corresponding problem complete.

### Problem 1: Representing SHA-256 Data

Before implementing SHA-256, investigate how the input, output, and intermediate data can be represented in Python.

Explain how you would represent:

- 32-bit words,
- sequences of 32-bit words,
- input messages,
- 512-bit message blocks,
- the final 256-bit hash value,
- big-endian integers.

For each representation, explain why it is appropriate and demonstrate your choices with small Python examples.

### Problem 2: SHA-256 Bitwise Operations

Implement the Boolean and bitwise functions used by SHA-256:

1. `Ch(x, y, z)`
2. `Maj(x, y, z)`
3. `Sigma0(x)` — written as $\Sigma_0^{256}(x)$ in the standard
4. `Sigma1(x)` — written as $\Sigma_1^{256}(x)$ in the standard
5. `sigma0(x)` — written as $\sigma_0^{256}(x)$ in the standard
6. `sigma1(x)` — written as $\sigma_1^{256}(x)$ in the standard

Use NumPy so that the values involved in these operations are represented as 32-bit unsigned integers.

For each function:

- provide an appropriate docstring,
- explain the operation in Markdown,
- implement the function directly from that definition,
- provide tests on appropriate inputs.

### Problem 3: Generating the SHA-256 Constants

The Secure Hash Standard defines the initial hash values and round constants used by SHA-256 using fractional parts of square and cube roots of prime numbers.

Use Python and NumPy to generate the 64 round constants specified in the standard.

Your solution should:

1. write a function `primes(n)` that generates the first `n` prime numbers,
2. calculate the cube roots of the first 64 primes,
3. extract the fractional part of each cube root,
4. convert the resulting to a 32-bit unsigned integer,
5. display the resulting constants in hexadecimal,
6. compare your results with the constants in the Secure Hash Standard.

### Problem 4: Padding and Parsing Messages

Write a generator function called `block_parse(msg)` that accepts a `bytes` object and yields the 512-bit message blocks required by SHA-256.

Each yielded block should contain sixteen 32-bit unsigned integers.

Implement the padding specified in sections 5.1.1 and 5.2.1 of the Secure Hash Standard, including:

- appending the `1` bit,
- appending the required zero bits,
- appending the original message length as a 64-bit integer,
- handling messages that require one or two final blocks,
- interpreting the message using the required byte order.

Test your implementation, including any boundary cases you can identify.

### Problem 5: The SHA-256 Compression Function

Implement the SHA-256 compression algorithm described in section 6.2.2 of the Secure Hash Standard.

Your implementation should explicitly construct the 64-word message schedule and perform the 64 rounds of the compression function.

Structure your implementation so that the major stages of the algorithm are identifiable in your code.

Explain:

- how the message schedule is constructed;
- the purpose of the eight working variables;
- how `Ch` and `Maj` are used;
- how the two $\Sigma$ functions are used;
- how the round constants are incorporated;
- how the working variables are updated;
- how the compressed state is combined with the previous hash state.

Use your `block_parse` generator and the functions implemented in the previous problems.

### Problem 6: Complete SHA-256

Combine your previous work into a function:

```python
sha256(msg)
```

The function should accept a `bytes` object and return its SHA-256 digest as a 64-character lowercase hexadecimal string.

Test your implementation against Python's `hashlib.sha256` using a range of inputs, including:

- the empty message,
- short ASCII strings,
- messages containing non-ASCII characters,
- messages whose lengths are close to padding boundaries,
- a longer message.

***

**End**
