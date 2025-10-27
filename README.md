# PearDriveCore development basic examples

> Tutorials showcasing the features of PearDrive Core

[![AGPL v3 License](https://img.shields.io/badge/license-AGPL%20v3-blue.svg)](./LICENSE)

> 🏗️ Up to date as of core 2.1.0

PearDriveCore is compatible with node.js and Pear Runtime environments. You can look in the package.json of an example project to see how mapping the node.js and Bare shims, which is necessary for running in Pear Runtime.

## Getting Started

1. Install dependencies through npm

   ```bash
   npm install
   ```

2. Run the corresponding commands for each lesson listed below

I recommend having the code on the left and the terminal on the right, so you can follow along the comments and code and see how they correlate to the output. This repo is very hand holdy, you should have a strong grasp on PearDriveCore's features by the end.

## Contents

> If you are just starting to learn how to use PearDriveCore, these examples are listed in the recommended order they should be reviewed.

1. **Creating a network:**

   - _File_: [~/1-two-peer-network.js](1-two-peer-network.js)
   - _Description_: Breaks down how to create a network of PearDrive instances

   ```bash
   # For node:
   npm run start-1

   # For pear:
   npm run start-1-pear
   ```

2. **Messaging**

   - _File_: [~/2-messaging.js](2-messaging.js)
   - _Description_: Breaks down the messaging system, for arbitrary communication between PearDrive instances on the same network.

   ```bash
   # For node:
   npm run start-2

   # For pear:
   npm start-2-pear
   ```

3. **File Transfers**

   - _File_: [~/3-file-transfers.js](3-file-transfers.js)
   - _Description_: Breaks down how transferring files between peers on the network works.

   ```bash
   # For node:
   npm run start-3

   # For pear:
   npm run start-3-pear
   ```

4. **Saving PearDrive**

   - _File_: [~/4-saving-peardrive.js](4-saving-peardrive.js)
   - _Description_: How to save and reload a PearDrive instance.

   ```bash
   # For node:
   npm run start-4

   # For pear:
   npm run start-4-pear
   ```

5. **View Data**

   - _File_: [~/5-view-data.js](5-view-data.js)
   - _Description_: View information about peers and files on the network.

   ```bash
   # For node:
   npm run start-5

   # For pear:
   npm run start-5-pear
   ```

6. **Event Listeners**

   - _File_: [~/6-event-listeners.js](6-event-listeners.js)
   - _Description_:Learn how to use event listeners to create a responsive app that will react to dynamic changes on the PearDrive network.

   ```bash
   # For node:
   npm run start-6

   # For pear:
   npm run start-6-pear
   ```
