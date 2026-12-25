# CipherFile

**Browser-based file encryption and decryption with AES-256-GCM.**

CipherFile is a Next.js application that uses the browser's native Web Crypto API to protect file contents without sending the selected file to an encryption server.

[![Next.js](https://img.shields.io/badge/Next.js-15.3.8-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Web Crypto](https://img.shields.io/badge/Web_Crypto-AES--256--GCM-16803C)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)

## Features

- Select or drag and drop a single file, then choose encryption or decryption.
- Generate a fresh 256-bit AES key and random initialization vector for encryption.
- Copy the exported JSON Web Key (JWK) for separate storage.
- Decrypt with the matching JWK; AES-GCM rejects altered ciphertext or an incorrect key.
- Download encrypted and decrypted bytes without sending them to a server.
- Preview decoded text after decryption, switch themes, and see success or error feedback.

## Preview

| Home | Choose action |
| --- | --- |
| ![Home](docs/home.png) | ![Choose action](docs/choose-action.png) |

| Encryption result | Decryption result |
| --- | --- |
| ![Encryption result](docs/encrypt-success.png) | ![Decryption result](docs/decrypt-success.png) |

[Decryption interface](docs/decrypt-screen.png)

## How it works

~~~mermaid
flowchart LR
  A[Local file] --> B[Browser Web Crypto]
  B --> C[Encrypted download]
  B --> D[Exported JWK]
  C --> E[AES-GCM decryption]
  D --> E
  E --> F[Decrypted download]
~~~

| Property | Implementation |
| --- | --- |
| Algorithm | AES-GCM, 256-bit generated keys |
| IV | Random 12-byte value for each encryption |
| Key representation | Exported and imported JWK JSON |
| Encrypted file | IV followed by Web Crypto ciphertext and authentication tag |
| Processing | FileReader, ArrayBuffer, Web Crypto and Blob downloads |

The exported key is **secret**. Keep it separate from the encrypted file and do not post it in issues, commits, or public messages. Losing the key means CipherFile cannot recover the data. Use a trusted browser and HTTPS (or localhost).

## Getting started

Recommended: Node.js 22 or 24, npm, Git, and a modern browser supporting Web Crypto.

~~~bash
git clone https://github.com/om-3/CipherFile.git
cd CipherFile
npm install
npm run dev
~~~

Open http://localhost:3000.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server on port 3000 |
| `npm run build` | Production build |
| `npm start` | Start the production build |
| `npm run typecheck` | TypeScript checks |

## Usage

1. Select a file and choose **Encrypt**.
2. Save the generated JWK securely and download the encrypted file.
3. To recover it, select the encrypted file, choose **Decrypt**, and paste the exact JWK.
4. Download the decrypted result. Verify important files against the original before deleting the original.

## Project structure

~~~text
src/
  app/                            Next.js pages, layout and global styles
  components/cipherfile/          Encryption/decryption UI and crypto helpers
  components/ui/                  Reusable interface components
  hooks/                          Toast and responsive helpers
  lib/                            Utility functions
docs/                             Screenshots and project blueprint
package.json                      Dependencies and scripts
next.config.ts                    Next.js configuration
~~~

## Current limitations and next steps

- One file at a time; entire files are loaded into memory, so large files can be resource-intensive.
- The text preview is not intended for binary files; use the downloaded file instead.
- No password-based key recovery, streaming encryption or bulk processing is implemented.
- Add automated round-trip, wrong-key and tamper-detection tests; improve large-file handling and key management.
- This is a portfolio implementation, not an independently audited security product.

## License and contributions

No repository-wide license file is currently present. Public visibility alone does not grant permission to redistribute the code. For changes, please discuss them with the maintainer before opening a pull request.

**Om Yerpude** · [GitHub](https://github.com/om-3) · [LinkedIn](https://www.linkedin.com/in/om-yerpude-dev)
