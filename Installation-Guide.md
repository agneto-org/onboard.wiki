# Installation Guide

Step-by-step instructions for setting up your development environment.

> ⏱️ **Estimated time**: 2-3 hours for complete setup

## Prerequisites

- Windows 10/11 (64-bit)
- Administrator access to your machine
- GitHub account with organization access
- Work email address

---

## .NET 10 SDK

1. Navigate to https://dotnet.microsoft.com/download
2. Download **.NET 10 SDK** (latest version)
3. Run the installer with default settings
4. **Verify installation**:
   ```powershell
   dotnet --version
   ```
   Expected output: `10.x.x`

---

## Visual Studio 2022

1. Download Visual Studio 2022 from https://visualstudio.microsoft.com
2. Launch the installer and select these **workloads**:
   - ✅ ASP.NET and web development
   - ✅ .NET desktop development
   - ✅ Data storage and processing

3. Under **Individual Components**, also select:
   - ✅ Git for Windows
   - ✅ GitHub extension for Visual Studio

4. Complete installation and sign in with your Microsoft account

### Recommended Extensions

After installation, install these extensions via `Extensions → Manage Extensions`:
- CodeMaid
- Productivity Power Tools
- ResXManager (for localization)

---

## IIS (Internet Information Services)

1. Open **Control Panel → Programs → Turn Windows features on or off**

2. Enable **Internet Information Services** with these sub-features:

   ```
   ☑️ Internet Information Services
      ☑️ Web Management Tools
         ☑️ IIS Management Console
      ☑️ World Wide Web Services
         ☑️ Application Development Features
            ☑️ .NET Extensibility 4.x
            ☑️ ASP.NET 4.x
         ☑️ Common HTTP Features
            ☑️ (Select all)
   ```

3. Click **OK** and wait for installation to complete

4. **Install ASP.NET Core Hosting Bundle**:
   - Download from: https://dotnet.microsoft.com/download/dotnet
   - Select your .NET version → Hosting Bundle

5. **Verify installation**:
   ```powershell
   inetmgr
   ```
   IIS Manager should open without errors.

---

## Postman

1. Download from https://www.postman.com/downloads
2. Run installer
3. Create or sign in to your Postman account
4. **Request access** to team workspace from your manager

### Initial Setup

After joining the team workspace:
- Import shared environment variables
- Review existing API collections
- Set up your local environment configuration

---

## VS Code & Notepad++

### VS Code

1. Download from https://code.visualstudio.com
2. Run installer with default settings
3. Install **recommended extensions**:

   ```
   # Essential Extensions
   - C# (Microsoft)
   - .NET Extension Pack
   - GitLens
   - Markdown All in One
   
   # Recommended
   - Prettier
   - Thunder Client (API testing)
   - Error Lens
   ```

### Notepad++

1. Download from https://notepad-plus-plus.org
2. Run installer with default settings

---

## Node.js

1. Download **LTS version** from https://nodejs.org
2. Run installer with default settings
3. **Verify installation**:
   ```powershell
   node --version
   npm --version
   ```

---

## GitHub CLI

1. Download from https://cli.github.com
2. Run installer
3. **Authenticate**:
   ```powershell
   gh auth login
   ```
4. Follow prompts:
   - Select **GitHub.com**
   - Select **HTTPS**
   - Authenticate via **browser**

5. **Verify**:
   ```powershell
   gh auth status
   ```

---

## Configure Commit Signing (GPG)

> ⚠️ **Important**: All commits must be signed per security policy.

### Install GPG

1. Download GPG4Win from https://www.gpg4win.org
2. Run installer (Kleopatra component is optional)

### Generate GPG Key

```powershell
# Generate a new key
gpg --full-generate-key
```

When prompted:
- Key type: `RSA and RSA`
- Key size: `4096`
- Expiration: `0` (doesn't expire) or your preference
- Name: Your full name
- Email: **Your work email**
- Passphrase: Create a secure passphrase

### Configure Git

```powershell
# List your keys to get KEY_ID
gpg --list-secret-keys --keyid-format=long

# Output will look like:
# sec   rsa4096/ABC123DEF456 2024-01-01
#                    ^^^^^^^^^^^^^^^^
#                    This is your KEY_ID

# Configure Git
git config --global user.signingkey YOUR_KEY_ID
git config --global commit.gpgsign true
git config --global gpg.program "C:\Program Files (x86)\GnuPG\bin\gpg.exe"
```

### Add Key to GitHub

1. Export your public key:
   ```powershell
   gpg --armor --export YOUR_KEY_ID
   ```

2. Copy the entire output (including `-----BEGIN PGP PUBLIC KEY BLOCK-----`)

3. Go to **GitHub → Settings → SSH and GPG keys → New GPG key**

4. Paste and save

### Verify Setup

```powershell
# Create a test commit
echo "test" > test.txt
git add test.txt
git commit -m "Test signed commit"

# Verify signature
git log --show-signature -1
```

Look for `Good signature` in the output.

---

## Jupyter Notebooks (.NET Interactive)

### Install .NET Interactive

```powershell
# Install the tool globally
dotnet tool install -g Microsoft.dotnet-interactive

# Install Jupyter kernel
dotnet interactive jupyter install
```

### VS Code Setup

1. Install extension: **.NET Interactive Notebooks**
2. Create a new file with `.dib` or `.ipynb` extension
3. Select **.NET Interactive** as the kernel

### Verify

Create a new notebook and run:
```csharp
Console.WriteLine("Hello from .NET Interactive!");
```

---

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| `dotnet` not recognized | Restart terminal or add to PATH |
| IIS won't start | Check Windows Features are enabled |
| GPG signing fails | Verify `gpg.program` path in git config |
| Postman can't connect | Check firewall settings |

### Getting Help

If you encounter issues not covered here:
1. Check the team wiki for known issues
2. Ask in the team chat channel
3. Contact IT Support

---

**Next**: [[Learning Plan]] →
