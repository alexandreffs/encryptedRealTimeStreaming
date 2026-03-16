# Secure UDP Video Streaming

This project extends a simple UDP video streaming system. The server reads video frames from a .dat file and sends them over UDP in real time, while the proxy forwards the stream to a media player such as VLC.

The goal of the project is to add security to the streaming pipeline through three different cryptographic approaches:

## Challenge 1 – AES-GCM

Frames are encrypted using AES-GCM, providing confidentiality, integrity, and authentication. The proxy decrypts and verifies each packet before forwarding it to the player.

## Challenge 2 – ChaCha20-Poly1305

The system is secured using ChaCha20-Poly1305, an AEAD cipher that also guarantees confidentiality, integrity, and authenticity of the transmitted frames.

## Challenge 3 – DPRG + XOR Stream Cipher

A custom Deterministic Pseudorandom Generator (DPRG) based on HMAC-SHA256 generates a reproducible keystream shared by the server and proxy. Each frame is encrypted using XOR with this keystream. The design ensures synchronization and fault tolerance in the presence of UDP packet loss, duplication, or reordering.

## How to Test

The system consists of three components:

1. secureStreamServer – reads the .dat movie file and sends encrypted frames via UDP
2. secureUDPproxy – receives the encrypted stream, decrypts it, and forwards it
3. VLC Media Player – receives the decrypted stream and plays the video

The pipeline is: StreamServer → UDP → Proxy → UDP → VLC

### Steps:

1. Open VLC and go to Media -> Open Network Stream
2. Enter udp://@:7777 and hit play
3. Choose either CHACHA or AES for the encryption scheme
4. Compile and run secureUDPproxy with java secureUDPproxy \<encrypt-scheme\> or prgUDPproxy with java prgUDPproxy
5. In a separate terminal secureStreamServer with java secureStreamServer movies/cars.dat localhost 8888 \<encrypt-scheme\> or prgStreamServer with java prgStreamServer movies/cars.dat localhost 8888
6. Go to VLC and enjoy
