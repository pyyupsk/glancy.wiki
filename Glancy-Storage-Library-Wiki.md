# Glancy Storage Library Wiki

## Table of Contents

- [Glancy Storage Library Wiki](#glancy-storage-library-wiki)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Installation](#installation)
  - [Usage](#usage)
    - [Basic Usage](#basic-usage)
    - [Advanced Features](#advanced-features)
  - [API Reference](#api-reference)
    - [Glancy Class](#glancy-class)
      - [Methods](#methods)
    - [AESEncryption Class](#aesencryption-class)
      - [Methods](#methods-1)
    - [LZWCompressor Class](#lzwcompressor-class)
      - [Methods](#methods-2)
  - [Contributing](#contributing)
  - [License](#license)

## Introduction

Glancy is a robust storage library that provides features like encryption, compression, and time-to-live (TTL) management for browser-based storage. It is built on top of `localStorage` and offers additional functionality to make client-side storage more secure and efficient.

Key Features:

- **Encryption**: AES encryption for secure data storage.
- **Compression**: LZW compression to reduce storage size.
- **TTL Management**: Automatic expiration of stored items.
- **Namespace Support**: Isolate storage items using namespaces.

## Installation

To install Glancy, use npm or yarn:

```bash
npm install glancy
```

or

```bash
yarn add glancy
```

## Usage

### Basic Usage

Here’s how to get started with Glancy:

```typescript
import { Glancy } from 'glancy';

const storage = new Glancy({
  namespace: 'myApp',
  encryption: {
    enabled: true,
    key: 'mySecretKey'
  },
  compress: true,
  defaultTTL: 3600000, // 1 hour
});


// Set a value
storage.set('user', { name: 'John Doe', age: 30 });

// Get a value
const user = storage.get('user');
console.log(user); // { name: 'John Doe', age: 30 }

// Remove a value
storage.remove('user');
```

### Advanced Features

- **Encryption**: Enable AES encryption by providing an `encryptionKey`.
- **Compression**: Enable LZW compression by setting `compress: true`.
- **TTL Management**: Set a default TTL or specify it per item.

```typescript
const storage = new Glancy({
  namespace: 'myApp',
  encryption: {
    enabled: true,
    key: 'mySecretKey'
  },
  compress: true,
  defaultTTL: 3600000, // 1 hour
});

// Set a value with custom TTL
storage.set('session', { token: 'abc123' }, 1800000); // 30 minutes

// Check if a key exists
if (storage.has('session')) {
  console.log('Session exists');
}

// Get remaining TTL
const ttl = storage.getTTL('session');
console.log(`TTL: ${ttl}ms`);
```

## API Reference

### Glancy Class

The main class for interacting with the storage system.

#### Methods

- **`get<T>(key: string): T | null`**: Retrieves a value from storage.
- **`set<T>(key: string, value: T, ttl?: number): void`**: Stores a value with an optional TTL.
- **`remove(key: string): void`**: Removes a value from storage.
- **`clear(): void`**: Clears all items in the namespace.
- **`keys(): string[]`**: Returns all keys in the namespace.
- **`has(key: string): boolean`**: Checks if a key exists and is not expired.
- **`touch(key: string, ttl?: number): boolean`**: Updates the TTL for an item.
- **`getTTL(key: string): number | null`**: Returns the remaining TTL for an item.
- **`size(): number`**: Returns the total size of all items in the namespace.

### AESEncryption Class

Handles AES encryption and decryption.

#### Methods

- **`encrypt(data: string): string`**: Encrypts a string.
- **`decrypt(data: string): string`**: Decrypts a string.

### LZWCompressor Class

Handles LZW compression and decompression.

#### Methods

- **`compressData(input: string): string`**: Compresses a string.
- **`decompressData(input: string): string`**: Decompresses a string.

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bugfix.
3. Submit a pull request with a detailed description of your changes.

## License

Glancy is licensed under the MIT License. See the [LICENSE](https://github.com/pyyupsk/glancy/blob/main/LICENSE) file for more details.