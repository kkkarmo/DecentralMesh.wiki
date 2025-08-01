# Frequently Asked Questions (FAQ)

Answers to common questions about the project's functionality, security, and goals.

---

### **Functionality Questions**

**Q: What is DecentralMesh?**

A: DecentralMesh is an experimental messaging application designed to work without central servers. It uses a hybrid model of Web Bluetooth for direct, offline communication with nearby devices and the IPFS network for encrypted, global messaging over the internet.

**Q: Why does the app use both Bluetooth and IPFS?**

A: The dual-channel approach creates a more resilient communication system:
*   **Bluetooth** is for local, offline-first messaging. It's perfect for communicating with people nearby when you don't have internet access.
*   **IPFS** is for global messaging. It allows you to communicate with anyone in the world who is connected to the network, without relying on a central server.

**Q: Do I need to install anything to use it?**

A: No. DecentralMesh is a web application that runs directly in your browser. You just need to download the project files and open the `index.html` file.

**Q: Which browsers are supported?**

A: For full functionality (including Bluetooth), you need a browser that supports the Web Bluetooth API, such as **Google Chrome** or **Microsoft Edge** on desktop and Android. The IPFS messaging feature will work on any modern browser, including Firefox and Safari, but the Bluetooth features will be disabled.

**Q: Can I use this on my iPhone?**

A: Unfortunately, no. Apple's iOS and Safari do not currently support the Web Bluetooth API, which is essential for the app's offline features.

---

### **Security Questions**

**Q: Are my messages secure and encrypted?**

A: Yes. Security is a core feature of the project, and encryption is handled differently depending on the channel:
*   **Bluetooth:** All communication over Bluetooth is **natively encrypted** by the Bluetooth protocol itself.
*   **IPFS:** All messages sent over the IPFS network are **end-to-end encrypted (E2EE)** using the AES-GCM standard from the Web Crypto API. Only someone with the correct shared secret key can decrypt and read the messages.

**Q: How can I be sure my data isn't being collected?**

A: The application is designed with privacy as a priority. It is a completely client-side application, meaning all the code runs directly in your browser. There is no central server to collect or store your messages, IP address, or any other personal data. You are in complete control.

**Q: If it's decentralized, who controls it?**

A: You do. In a decentralized network, control is distributed among the users rather than being held by a single company. Each user's device acts as a small part of the network.

---

### **Project Questions**

**Q: Is this related to blockchain or cryptocurrency?**

A: Not directly at this stage. While it uses decentralized principles similar to those found in blockchain technology (like peer-to-peer networking with IPFS), it does not have its own cryptocurrency or token.

**Q: What is the main goal of this project?**

A: The primary goal is to serve as an educational tool and a proof-of-concept to demonstrate that it is possible to build practical, secure, and serverless communication tools using modern web technologies.

**Q: What is the future vision for DecentralMesh?**

A: The long-term vision includes implementing more advanced features like a secure way to exchange encryption keys, multi-hop mesh networking to extend Bluetooth range, and potentially creating a native mobile app. For more details, see the **[[Project Roadmap]]**.
