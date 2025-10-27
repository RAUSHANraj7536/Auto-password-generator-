#!/usr/bin/env python3
"""
Random Password Wordlist Generator

Generates 1,000,000 cryptographically secure random passwords.
Each password is on a separate line.

Customizable:
- Password length (default: 12)
- Character set (letters, digits, symbols)
- Output filename (default: randwordlist.txt)
- Number of passwords (default: 1_000_000)

Uses secrets module for cryptographically strong randomness.
Streams to disk (low memory usage).
"""

import argparse
import secrets
import string
import sys
from typing import TextIO

def generate_password(length: int, charset: str) -> str:
    """Generate a single random password of given length from charset."""
    return ''.join(secrets.choice(charset) for _ in range(length))

def main():
    parser = argparse.ArgumentParser(
        description="Generate a random password wordlist (default: 1M entries)"
    )
    parser.add_argument(
        "-n", "--num-passwords",
        type=int,
        default=1_000_000,
        help="Number of passwords to generate (default: 1000000)"
    )
    parser.add_argument(
        "-l", "--length",
        type=int,
        default=12,
        help="Password length (default: 12)"
    )
    parser.add_argument(
        "-o", "--outfile",
        type=str,
        default="randwordlist.txt",
        help="Output filename (default: randwordlist.txt)"
    )
    parser.add_argument(
        "--no-symbols",
        action="store_true",
        help="Exclude symbols (use only letters + digits)"
    )
    parser.add_argument(
        "--only-digits",
        action="store_true",
        help="Use only digits (0-9)"
    )
    parser.add_argument(
        "--only-lower",
        action="store_true",
        help="Use only lowercase letters"
    )
    parser.add_argument(
        "--stdout",
        action="store_true",
        help="Output to stdout instead of file"
    )
    args = parser.parse_args()

    # Build character set
    if args.only_digits:
        charset = string.digits
    elif args.only_lower:
        charset = string.ascii_lowercase
    elif args.no_symbols:
        charset = string.ascii_letters + string.digits
    else:
        # Default: letters + digits + safe symbols (no quotes, backslashes, etc.)
        charset = string.ascii_letters + string.digits + "!@#$%^&*()_+-=[]{}|;:,.<>?"

    if args.length < 1:
        print("Error: Password length must be >= 1", file=sys.stderr)
        sys.exit(1)
    if args.num_passwords < 1:
        print("Error: Number of passwords must be >= 1", file=sys.stderr)
        sys.exit(1)

    total = args.num_passwords
    outfile: TextIO

    if args.stdout:
        outfile = sys.stdout
        print(f"Generating {total:,} random passwords to stdout...", file=sys.stderr)
    else:
        outfile = open(args.outfile, 'w', buffering=1024*1024)  # 1MB buffer
        print(f"Generating {total:,} random passwords to '{args.outfile}'...")

    try:
        for i in range(total):
            pwd = generate_password(args.length, charset)
            outfile.write(pwd + '\n')
            # Optional: progress every 10%
            if not args.stdout and total > 100_000 and i % (total // 10) == 0 and i > 0:
                print(f"  {i:,} / {total:,} ({int(100 * i / total)}%)", file=sys.stderr)
        if not args.stdout:
            outfile.close()
            print(f"✅ Done! {total:,} passwords written to '{args.outfile}'")
    except KeyboardInterrupt:
        print("\n⚠️ Interrupted by user", file=sys.stderr)
        if not args.stdout:
            outfile.close()
        sys.exit(1)
    except Exception as e:
        print(f"❌ Error: {e}", file=sys.stderr)
        if not args.stdout:
            outfile.close()
        sys.exit(1)

if __name__ == "__main__":
    main()
