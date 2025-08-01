# Project Roadmap

This document outlines the future development plans for DecentralMesh.

### ✅ Current Stage: Proof of Concept

-   [x] Basic UI for messaging.
-   [x] Web Bluetooth device discovery and connection.
-   [x] Simulated IPFS PubSub channel for messaging.
-   [x] End-to-end encryption (AES-GCM) implemented for the IPFS channel.
-   [x] Hybrid logic to switch between Bluetooth and IPFS.

### 🎯 Short-Term Goals (The Next 3 Months)

-   [ ] **Improved UI/UX:** Refine the user interface and provide better feedback on connection status and message delivery.
-   [ ] **Secure Key Exchange:** Implement a basic method for users to securely exchange their shared secret key (e.g., using a QR code).
-   [ ] **Real IPFS Integration:** Replace the simulated IPFS functionality with a true browser-based IPFS node using a library like **Helia**.
-   [ ] **Android Wrapper:** Create a simple native Android wrapper for the web app to improve performance and accessibility on mobile.

### 🚀 Long-Term Vision

-   **Multi-hop Mesh Networking:** Extend Bluetooth capabilities to allow messages to "hop" across multiple devices, dramatically increasing the range of the local mesh.
-   **Contact Management:** A simple system for managing contacts and their public keys.
-   **File Sharing:** Allow users to send files over both Bluetooth and IPFS channels.
-   **Incentive Layer:** Explore the possibility of using a token or cryptocurrency to incentivize users to run nodes and relay messages.
