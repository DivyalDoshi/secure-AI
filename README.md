
# Secure Password Manager

![Screenshot 2025-03-24 163355](https://github.com/user-attachments/assets/687b9e37-fc94-42f5-9e95-3a3ef925dd1e)

A secure, user-friendly password manager that helps you create, store, and manage all your passwords in one place with bank-level encryption.

## Features

- **Secure Password Storage**: Store all your passwords in one secure location with AES-256 encryption
- **Password Generator**: Create strong, unique passwords with customizable options
- **Security Analysis**: Automatically analyze password strength and security vulnerabilities
- **Breach Detection**: Check if your passwords have been exposed in data breaches
- **Cross-Device Access**: Access your passwords from any device
- **Zero-Knowledge Architecture**: Your master password is never stored or transmitted
- **Local Storage**: All data is stored locally on your device for maximum privacy

## Tech Stack

This project is built with:

- **React**: Frontend UI library
- **TypeScript**: Type-safe JavaScript
- **Tailwind CSS**: Utility-first CSS framework
- **Shadcn/UI**: High-quality UI components
- **Framer Motion**: Animation library
- **Crypto-JS**: Encryption library for secure password storage
- **React Router**: For navigation between pages

## Getting Started

1. Clone the repository
   ```
   git clone https://github.com/your-username/secure-password-manager.git
   ```

2. Install dependencies
   ```
   npm install
   ```

3. Start the development server
   ```
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:8080`

## Security Features

### Encryption

The application uses AES-256 encryption with the following security features:

- Client-side encryption/decryption (your data never leaves your device unencrypted)
- Secure key derivation using PBKDF2 with 10,000 iterations
- Random IV generation for each encryption operation
- No passwords are stored in plain text

### Master Password

Your master password is:
- Never stored anywhere
- Never sent to any server
- Used only to derive encryption keys locally
- The only way to access your passwords

## Pages

- **Home**: Landing page with information about the app
- **Login/Signup**: Create an account or log in
- **Vault**: View and manage all your saved passwords
- **Add Password**: Add new passwords to your vault
- **Generator**: Create secure, random passwords
- **Security**: View security status and recommendations

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Disclaimer

While this password manager implements strong security measures, no system is completely immune to all potential attacks. Use at your own risk and always maintain backups of your important passwords.
