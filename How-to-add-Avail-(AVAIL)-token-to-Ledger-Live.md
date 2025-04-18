Avail DA is a modular blockchain built for the next generation of rollups by being an effective and efficient solution for the [data availability problem](https://blog.availproject.org/data-availability-what-is-it/)

The AVAIL token is the native token of the Avail DA, used to perform basic transactions, as well as to submit data. It therefore becomes crucial to store your AVAIL tokens securely, especially for wallets with large amounts of them.

![1-134](https://github.com/user-attachments/assets/d9f31f77-6ead-4ce6-9e12-ee1a08622e0e)

**This guide will take you through verifying, rejecting, and approving a transaction on Avail DA using a Ledger wallet.**

**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)

**Before you start:**
---------------------

1.  A ledger device.
    
2.  The Avail app for ledger should be installed on your ledger device.
    

If you’re using a new ledger device, it is highly recommended to ensure its firmware is up to date before anything else. You can update its firmware using the Ledger live app.

**Set up your Ledger from scratch**
-----------------------------------

### **Video guide**

If YouTube is more your style, you can watch the video guide below:

[How to use a ledger hardware on Avail DA](https://youtu.be/K-mCPqTw0yU)

### **Install the Avail app on your ledger device**

1.  Open the Ledger live app and navigate to the ‘My Ledger’ tab from the sidebar.
    
2.  Search for the Avail app inside the app catalog, and install it on your device.

![2-72-768x415](https://github.com/user-attachments/assets/09666188-e06e-43cc-a2eb-1e94767a464e)
    
3.  Once installed, this is what your ledger device’s homepage should look like:
    
![3-768x363](https://github.com/user-attachments/assets/1ebd601f-cc89-43f6-a9e3-fd24595db117)

### **Open the Avail app on your ledger device**

Please note that you will need to have the Avail app open on your ledger device to interact with Avail DA in any capacity.

This is what your ledger device should display when the Avail app is opened:

![4-35-1024x576](https://github.com/user-attachments/assets/1bb76da6-3c7f-4a6b-a95c-542bdf5e4e17)

### **Derive an Avail DA account online using your ledger device**

1.  Go to the settings tab of the Avail apps explorer
    
2.  Click on manage hardware connections and select Attach Ledger via WebUSB, then save the changes.

![5-32-1024x591](https://github.com/user-attachments/assets/ea4380af-c6ef-4c64-b7df-846739ca1879)
    
3.  Go to the accounts tab of the Avail apps explorer
    
4.  Click on From Ledger.
    
![6-25-1024x574](https://github.com/user-attachments/assets/c75c0308-a5f9-4769-8011-b2d651b93885)

5.  A form will pop up. Give your derived account a random name.
    
6.  Choose a top-level and a second-level derivation for your account. We’ll be going with 0 and 0 respectively.
    
![7-19-1024x469](https://github.com/user-attachments/assets/c45a734b-0b05-4eb4-a474-c3c9bb34cc8a)

Any account address generated from your ledger will be a unique combination of your ledger device’s seed phrase, the top-level derivation, and the second-level derivation. This means if you re-connect to the avail apps explorer with the same ledger device in the future (that has not been reset), and use the same top-level and second-level derivations, you will get the same account address.

1.  This is what the accounts tab should look like after you’ve derived a hardware account:

![8-21-1024x512](https://github.com/user-attachments/assets/6987acec-1011-4365-a072-f11ae5499feb)
    
2.  Make sure to send some AVAIL to this account to interact with Avail DA.
    

### **Sign a transaction on Avail DA using your ledger device**

1.  Click on the send button alongside your ledger wallet.
    
2.  Enter a recipient’s address and an amount to send.
    
3.  Click on Make Transfer.
    
4.  Make sure the app id is 0 if you’re performing a simple transaction.
    

Please note that non-zero app IDs are used to submit data to Avail DA. For all top-level/simple transactions, the correct app ID is 0.

1.  Click on Sign and Submit.
    
2.  At this point, the explorer UI will wait for a signing/rejection of the transaction from your ledger device.
    
3.  You can verify important details of the transaction from your ledger device, including the destination address and the amount of AVAIL being transferred. This is what it should look like:

![9-14-1024x576](https://github.com/user-attachments/assets/c36d3827-0de5-4c7f-a054-b464be392deb)
    
4.  Once you are done verifying, Approve or Reject the transaction using the buttons on your ledger device.
    
5.  Once the transaction has been finalized, you will see a success message on the explorer UI:

![10-10-1024x601](https://github.com/user-attachments/assets/aea8cd9a-0868-49b4-9a77-5e2ded20a8b2)


