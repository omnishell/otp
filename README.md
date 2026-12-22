```python
             /00
            | 00
  /000000  /000000    /000000
 /00__  00|_  00_/   /00__  00
| 00  \ 00  | 00    | 00  \ 00
| 00  | 00  | 00 /00| 00  | 00
|  000000/  |  0000/| 0000000/
 \______/    \___/  | 00____/
                    | 00
                    | 00
                    |__/
```

# About

`otp` is a multi-factor authentication tool for the [Omni framework](https://github.com/omnishell/omni). It stores OTP secrets, parses `otpauth://` URIs, generates TOTP codes with `oathtool`, and optionally copies them to the clipboard with `xclip`.

# Install

## Dependencies

- `bash`
- `oathtool`
- Optional: `xclip`

## Installation

```bash
omni providers install omni
omni tools use otp --provider omni
```

# Basic Usage

```bash
export OTP_SECRETS_FILE="$HOME/.omni/otp_secrets"

# Register an entry
otp new github "otpauth://totp/GitHub:alice?secret=JBSWY3DPEHPK3PXP&issuer=GitHub"

# Generate a code
otp github

# List registered entries
otp list
```

# Docs

For more details, see [docs/](docs/) or execute `omni doc otp`.
