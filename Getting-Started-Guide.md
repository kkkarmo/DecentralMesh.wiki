# Getting Started Guide

This guide will walk you through the process of running the DecentralMesh application on your local machine.

## Prerequisites

Before you begin, you will need a modern web browser that supports the **Web Bluetooth API**. As of now, this includes:

*   Google Chrome (Desktop and Android)
*   Microsoft Edge (Desktop)
*   Opera (Desktop and Android)

**Note:** Firefox and Safari (on both desktop and iOS) do not currently support the Web Bluetooth API, so the Bluetooth features of this app will not work on those browsers. The IPFS messaging feature, however, should work on any modern browser.

## How to Run the Application

You do not need to install any software other than a compatible web browser.

1.  **Download the Project Files:**
    *   Go to the main [Code](https://github.com/kkkarmo/DecentralMesh) page of the repository.
    *   Click the green "Code" button and select **"Download ZIP"**.
    *   Extract the downloaded ZIP file to a folder on your computer.

2.  **Open the Application:**
    *   Navigate into the folder you just unzipped.
    *   Find the `index.html` file and open it with a compatible browser (like Google Chrome).

That's it! The application is now running locally in your browser.

## How to Test the Features

To properly test the peer-to-peer functionality, you will need to run the application in two separate places. This can be:

*   Two different browser tabs or windows on the same computer.
*   Two different computers on the same network.
*   A computer and an Android phone with Chrome.

### Testing Encrypted IPFS Messaging

This tests the end-to-end encrypted communication over the internet.

1.  Open the `index.html` file in two separate browser tabs.
2.  In the first tab, go to the **E2E Encryption** card and type a password into the "Enter Shared Secret Key" box (e.g., `hello123`). Press Enter.
3.  In the second tab, enter the **exact same password** (`hello123`) and press Enter. You should see a "Encryption key set" system message in both tabs.
4.  In the first tab, type a message into the chat box and click "Send".
5.  You will see the message appear on the right side of the chat window. A moment later, it will appear on the left side of the chat window in the **second tab**, demonstrating that the encrypted message was sent and successfully decrypted.

### Testing Bluetooth Messaging

This tests the direct, offline communication between two devices. This requires two separate physical devices with Bluetooth capabilities (e.g., a laptop and an Android phone).

1.  Open the `index.html` file on both devices using Google Chrome.
2.  On the first device, click the **"Scan Devices"** button. Your browser will pop up a window showing nearby Bluetooth devices.
3.  On the second device, ensure Bluetooth is enabled and discoverable.
4.  Select the second device from the list in the pop-up window on the first device and click "Pair".
5.  Once connected, the "Bluetooth Status" will change to "Connected" on the first device.
6.  Now, any message you send from the first device will be transmitted directly over Bluetooth.
