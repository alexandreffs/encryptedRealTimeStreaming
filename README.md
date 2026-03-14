# Secure UDP Video Streaming

This project extends a simple UDP video streaming system. The server reads video frames from a .dat file and sends them over UDP in real time, while the proxy forwards the stream to a media player such as VLC.

The goal of the project is to add security to the streaming pipeline through three different cryptographic approaches:

## Challenge 1 – AES-GCM

Frames are encrypted using AES-GCM, providing confidentiality, integrity, and authentication. The proxy decrypts and verifies each packet before forwarding it to the player.

## Challenge 2 – ChaCha20-Poly1305

The system is secured using ChaCha20-Poly1305, an AEAD cipher that also guarantees confidentiality, integrity, and authenticity of the transmitted frames.

## Challenge 3 – DPRG + XOR Stream Cipher

A custom Deterministic Pseudorandom Generator (DPRG) based on HMAC-SHA256 generates a reproducible keystream shared by the server and proxy. Each frame is encrypted using XOR with this keystream. The design ensures synchronization and fault tolerance in the presence of UDP packet loss, duplication, or reordering.
