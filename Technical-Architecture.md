# Technical Architecture

DecentralMesh is built on a foundation of modern web technologies designed for decentralization and security.

### Core Components

1.  **Web Bluetooth API**
    *   **Purpose:** Enables direct, offline communication between two nearby devices.
    *   **Mechanism:** It uses Bluetooth Low Energy (BLE) to scan for and connect to other peers. The communication channel established over Bluetooth is natively encrypted by the BLE protocol standard (AES-CCM).

2.  **IPFS (Simulated via PubSub)**
    *   **Purpose:** Provides a global, decentralized messaging layer for users who are not in direct Bluetooth range but have internet access.
    *   **Mechanism:** The application uses the Publish-Subscribe (PubSub) pattern. Users subscribe to a shared topic, and messages published to this topic are gossiped throughout the network to all subscribers.

3.  **Web Crypto API (for E2EE)**
    *   **Purpose:** Secures all messages sent over the public IPFS PubSub channel.
    *   **Mechanism:** Before a message is sent, it is encrypted using **AES-GCM** with a 256-bit key. This key is derived from a user-provided shared secret using **PBKDF2**. This ensures that even though the encrypted data travels over a public network, only a recipient with the correct secret key can decrypt and read the message.

### Communication Flow

1.  The user types a message.
2.  The application checks if a Bluetooth peer is connected.
    *   **If YES:** The message is sent directly over the secure Bluetooth channel.
    *   **If NO:** The message is encrypted using the shared secret key. The resulting ciphertext is then published to the IPFS PubSub topic for global distribution.
3.  When an incoming message is received, the app determines its origin.
    *   **From Bluetooth:** The message is displayed directly.
    *   **From IPFS:** The app attempts to decrypt the message using the shared secret key. If successful, the plaintext is displayed. If not, an error is shown.
