# crypt-toggle
Encrypt local directory tree via OpenSSL into a single .enc file, or if only that .enc file is found, decrypt it.

Copy-paste to your local folder:
```
#!/bin/bash

# Check if OpenSSL is available
if ! command -v openssl &> /dev/null; then
    echo "Error: OpenSSL is not installed or not in PATH"
    exit 1
fi

SCRIPT_NAME=$(basename "$0")
ENC_FILE="archive.tar.gz.enc"

# Count files excluding script and .enc file
file_count=$(find . -maxdepth 1 -type f ! -name "$SCRIPT_NAME" ! -name "*.enc" | wc -l)
dir_count=$(find . -maxdepth 1 -type d ! -name "." | wc -l)

if [ $file_count -gt 0 ] || [ $dir_count -gt 0 ]; then
    # Mode 1: Encrypt
    echo "Files/directories found. Creating encrypted archive..."

    # Create tar.gz of everything except script and .enc files
    tar -czf archive.tar.gz --exclude="$SCRIPT_NAME" --exclude="*.enc" *

    # Encrypt the archive
    openssl enc -aes-256-cbc -salt -in archive.tar.gz -out "$ENC_FILE"

    # Remove original files and archive
    find . -maxdepth 1 ! -name "$SCRIPT_NAME" ! -name "*.enc" -exec rm -rf {} +
    rm -f archive.tar.gz

    echo "Encryption complete. Only $SCRIPT_NAME and $ENC_FILE remain."

elif [ -f "$ENC_FILE" ]; then
    # Mode 2: Decrypt
    echo "Encrypted archive found. Decrypting..."

    # Decrypt the archive
    openssl enc -aes-256-cbc -d -in "$ENC_FILE" -out archive.tar.gz

    if [ $? -eq 0 ]; then
        # Extract the archive
        tar -xzf archive.tar.gz

        # Clean up
        rm -f archive.tar.gz "$ENC_FILE"

        echo "Decryption and extraction complete."
    else
        echo "Decryption failed. Check your password."
    fi

else
    echo "Nothing to encrypt or decrypt."
fi
```
