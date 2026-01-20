A simple Node.js terminal-based application that generates a QR code image for any website URL entered by the user.
The project uses popular npm packages and Node’s native modules.

🚀 Features

Takes website URL input from the user via terminal
Generates a QR code image for the given URL
Saves the QR code as an image file
Stores the entered URL in a text file
Runs completely in the VS Code terminal (CLI-based)

🛠️ Technologies Used

Node.js
Inquirer – for user input
qr-image – to generate QR codes
fs (File System) – native Node.js module for file handling

📂 Project Structure
qr-code-generator/
│
├── index.js
├── package.json
├── package-lock.json
├── qr_image.png
├── URL.txt
└── README.md

📦 Required npm Packages

Install the required dependencies using:
npm install inquirer qr-image

▶️ How to Run the Project

Open the project folder in VS Code
Open the terminal
Run the following command:
node index.js
Enter a website URL when prompted
A QR code image will be generated
The entered URL will be saved in a text file

🧠 How It Works

The inquirer package prompts the user to enter a URL.
The qr-image package converts the URL into a QR code image.
The QR image is saved as a .png file.
The fs module creates a .txt file and stores the user-entered URL.

📸 Sample Output

QR Code Image: qr_image.png
Saved URL File: URL.txt

📌 Use Cases

Quickly generate QR codes for websites
Learn how to use npm packages in Node.js
Practice CLI-based Node.js applications
Understand file handling using native Node modules

📄 License

This project is for learning and educational purposes.

🙌 Acknowledgements

Node.js Documentation
npm Packages: inquirer, qr-image
