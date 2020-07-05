Welcome to the padding-oracle-attack-explained wiki!

## 1.- Summary

## 2.- Overview

The padding oracle attack is a spectacular attack because it allows to decrypt a message that has been intercepted if the message was encrypted using CBC mode. 
For this, the size of the blocks used for encryption will require only being able to ensure that 

we are able to obtain a response from the server that will serve us from Oracle (we'll come back to these in more detail later in this report). We will be able to
then decrypt the entire message except the first block.   

However, we will focus on how to use this vulnerability and propose a
python script that decrypts a message encrypted in AES-CBC.

## 3.- AES-CBC Ciphering
### 3.1- AES

The Advanced Encryption Standard (AES) is a specification for the encryption of electronic data established by the U.S. National Institute of Standards and Technology (NIST) in 2001.

### 3.2- Cipher Block Chaining (CBC)
In CBC mode, each block of plaintext is XORed with the previous ciphertext block before being encrypted. This way, each ciphertext block depends on all plaintext blocks processed up to that point. To make each message unique, an initialization vector must be used in the first block. 


CBC has been the most commonly used mode of operation. Its main drawbacks are that encryption is sequential (i.e., it cannot be parallelized), and that the message must be padded to a multiple of the cipher block size.

Decrypting with the incorrect IV causes the first block of plaintext to be corrupt but subsequent plaintext blocks will be correct. This is because each block is XORed with the ciphertext of the previous block, not the plaintext, so one does not need to decrypt the previous block before using it as the IV for the decryption of the current one. This means that a plaintext block can be recovered from two adjacent blocks of ciphertext. 

### 3.3 - Applications


* * *
## PKCS7 padding validation function



## Ask the Oracle



## CBC mode vulnerability



## Padding Oracle Attack