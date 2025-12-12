# Setup Checklist

Verify your development environment is properly configured before starting the learning plan.

## Environment Verification

Run through each item and confirm it works correctly.

### Core Development Tools

- [ ] **.NET SDK installed**
  ```powershell
  dotnet --version
  # Expected: 10.x.x
  ```

- [ ] **Visual Studio opens and builds solution**
  ```
  1. Open Visual Studio 2022
  2. Clone team repository
  3. Build solution (Ctrl+Shift+B)
  4. Run tests (Ctrl+R, A)
  ```

- [ ] **VS Code installed with extensions**
  ```powershell
  code --list-extensions
  # Should include: ms-dotnettools.csharp
  ```

### Web Server

- [ ] **IIS Manager opens**
  ```powershell
  inetmgr
  # IIS Manager window should open
  ```

- [ ] **ASP.NET Core Hosting Bundle installed**
  ```powershell
  # Check in IIS Manager:
  # Modules → AspNetCoreModuleV2 should exist
  ```

### Version Control

- [ ] **GitHub CLI authenticated**
  ```powershell
  gh auth status
  # Expected: Logged in to github.com
  ```

- [ ] **GPG signing configured**
  ```powershell
  git config --global commit.gpgsign
  # Expected: true
  
  git config --global user.signingkey
  # Expected: Your key ID
  ```

- [ ] **Test commit is signed**
  ```powershell
  # Create a test commit in any repo
  git commit --allow-empty -m "Test signed commit"
  git log --show-signature -1
  # Expected: "Good signature from..."
  
  # Push and verify "Verified" badge appears on GitHub
  ```

### Project Access

- [ ] **Repository cloned**
  ```powershell
  # Navigate to project directory
  cd C:\Projects\[your-project]
  git status
  # Expected: On branch main, working tree clean
  ```

- [ ] **Project builds successfully**
  ```powershell
  dotnet build
  # Expected: Build succeeded, 0 errors
  ```

- [ ] **Tests pass**
  ```powershell
  dotnet test
  # Expected: All tests passed
  ```

### Tools & Services

- [ ] **JIRA access confirmed**
  ```
  1. Navigate to team JIRA board
  2. Verify you can see project backlog
  3. Confirm you're assigned to the team
  ```

- [ ] **Postman team workspace access**
  ```
  1. Open Postman
  2. Navigate to Workspaces
  3. Verify team workspace is visible
  4. Import team environment variables
  ```

- [ ] **Node.js installed**
  ```powershell
  node --version
  # Expected: v18.x.x or higher
  
  npm --version
  # Expected: 9.x.x or higher
  ```

### Optional Tools

- [ ] **Jupyter Notebooks (.NET Interactive)**
  ```powershell
  dotnet tool list -g
  # Should include: microsoft.dotnet-interactive
  ```

- [ ] **Notepad++ installed**
  ```
  Verify it opens from Start menu
  ```

---

## Quick Verification Script

Save this as `verify-setup.ps1` and run it:

```powershell
Write-Host "=== Development Environment Check ===" -ForegroundColor Cyan

# .NET
Write-Host "`n[.NET SDK]" -ForegroundColor Yellow
dotnet --version

# Git
Write-Host "`n[Git Configuration]" -ForegroundColor Yellow
Write-Host "Signing enabled: $(git config --global commit.gpgsign)"
Write-Host "Signing key: $(git config --global user.signingkey)"

# GitHub CLI
Write-Host "`n[GitHub CLI]" -ForegroundColor Yellow
gh auth status 2>&1 | Select-Object -First 2

# Node.js
Write-Host "`n[Node.js]" -ForegroundColor Yellow
Write-Host "Node: $(node --version)"
Write-Host "npm: $(npm --version)"

# .NET Interactive
Write-Host "`n[.NET Interactive]" -ForegroundColor Yellow
$interactive = dotnet tool list -g | Select-String "dotnet-interactive"
if ($interactive) { Write-Host "Installed" -ForegroundColor Green } 
else { Write-Host "Not installed" -ForegroundColor Red }

Write-Host "`n=== Check Complete ===" -ForegroundColor Cyan
```

---

## Troubleshooting Common Issues

### "dotnet" is not recognized

**Solution**: Add .NET to PATH or restart your terminal
```powershell
# Add to PATH manually
$env:PATH += ";C:\Program Files\dotnet"
```

### GPG signing fails with "secret key not available"

**Solution**: Verify your key ID matches
```powershell
gpg --list-secret-keys --keyid-format=long
git config --global user.signingkey  # Compare these
```

### IIS Manager won't open

**Solution**: Ensure Windows Features are enabled
```powershell
# Run as Administrator
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServerRole
Enable-WindowsOptionalFeature -Online -FeatureName IIS-ManagementConsole
```

### Postman can't reach local APIs

**Solution**: Check Windows Firewall settings or try:
```
Settings → Proxy → Turn off system proxy
```

---

## Sign-Off

Once all items are checked:

1. ✅ Notify your mentor that setup is complete
2. ✅ Schedule a walkthrough if needed
3. ✅ Begin [[Learning Plan|Week 1 of the Learning Plan]]

---

**← Previous**: [[Resources]] | **Back to**: [[Home]]
