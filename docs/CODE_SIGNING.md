# Code Signing Requirements

## Overview

Code signing is essential for one-click installation and user trust. It ensures that:
- Users can install without security warnings
- Operating systems trust the application
- Automatic updates work seamlessly
- Enterprise deployment is possible

## Platform Requirements

### macOS Code Signing

#### Prerequisites
- **Apple Developer Account** ($99/year)
- **Developer ID Certificate** (for distribution outside Mac App Store)
- **Xcode** or Command Line Tools installed

#### Certificate Types
1. **Developer ID Application Certificate**
   - For distributing outside Mac App Store
   - Required for our use case
   - Allows Gatekeeper approval

2. **Developer ID Installer Certificate**
   - For pkg installers (optional)
   - We'll primarily use .dmg files

#### Setup Process
1. Log into [Apple Developer Portal](https://developer.apple.com/account/)
2. Navigate to Certificates, Identifiers & Profiles
3. Create new Certificate → Developer ID Application
4. Download and install in Keychain Access
5. Export certificate and private key for CI/CD

#### Environment Variables for CI/CD
```bash
# Base64 encoded certificate and private key
APPLE_CERTIFICATE_BASE64=""
APPLE_CERTIFICATE_PASSWORD=""

# Apple Developer credentials for notarization
APPLE_ID=""
APPLE_PASSWORD=""  # App-specific password
APPLE_TEAM_ID=""
```

#### Notarization Process
- Required for macOS 10.15+ (Catalina and later)
- Automated via `xcrun notarytool`
- Ensures malware scanning by Apple
- Can take 2-15 minutes per build

### Windows Code Signing

#### Prerequisites
- **Code Signing Certificate** from trusted CA
- **signtool.exe** (included in Windows SDK)

#### Certificate Options
1. **Extended Validation (EV) Certificate** (Recommended)
   - Hardware token required
   - Immediate SmartScreen reputation
   - ~$300-400/year

2. **Standard Code Signing Certificate**
   - File-based certificate
   - Requires reputation building
   - ~$100-200/year

#### Recommended Providers
- **DigiCert** - Industry standard, good Tauri support
- **Sectigo** - Cost-effective alternative
- **GlobalSign** - Good reputation, enterprise focused

#### Setup Process
1. Purchase certificate from CA
2. Complete validation process (1-5 business days)
3. Install certificate on signing machine
4. Export for CI/CD use

#### Environment Variables for CI/CD
```bash
# Certificate file and password
WINDOWS_CERTIFICATE_BASE64=""
WINDOWS_CERTIFICATE_PASSWORD=""

# Or certificate thumbprint (if installed on runner)
WINDOWS_CERTIFICATE_THUMBPRINT=""
```

#### SmartScreen Reputation
- New certificates trigger "Unknown Publisher" warnings
- Reputation builds over time with downloads
- EV certificates start with good reputation
- Can take weeks/months to build reputation with standard certificates

### Linux Code Signing

#### Package Signing
- **GPG Key** for package repositories
- Repository-specific signing for distribution

#### Setup Process
1. Generate GPG key pair
2. Upload public key to package repositories
3. Sign packages during build

#### Environment Variables
```bash
# GPG private key for package signing
GPG_PRIVATE_KEY=""
GPG_PASSPHRASE=""
```

## Implementation Strategy

### Phase 1: Basic Signing Setup
1. **macOS**: Developer ID certificate for .dmg files
2. **Windows**: Standard code signing certificate for .msi files
3. **Linux**: GPG signing for .deb/.rpm packages

### Phase 2: CI/CD Integration
1. Secure certificate storage in GitHub Secrets
2. Automated signing in build pipeline
3. Notarization for macOS builds

### Phase 3: Enhanced Security
1. **Windows**: Upgrade to EV certificate for better reputation
2. **macOS**: App Store distribution (optional)
3. **Linux**: Repository hosting for automatic updates

## Cost Estimates

### Annual Costs
- **Apple Developer Account**: $99/year
- **Windows Code Signing Certificate**: $100-400/year
- **Total**: ~$200-500/year

### Time Investment
- **Initial Setup**: 1-2 weeks (including validation delays)
- **CI/CD Integration**: 2-3 days
- **Maintenance**: Minimal (annual renewals)

## Security Considerations

### Certificate Protection
- Store private keys securely
- Use GitHub Secrets for CI/CD
- Implement key rotation policies
- Monitor certificate expiration

### Best Practices
- Use separate certificates for different environments
- Implement timestamping to extend certificate validity
- Regular security audits of signing process
- Backup certificates securely

## GitHub Actions Integration

### Secrets Configuration
```yaml
secrets:
  # macOS
  APPLE_CERTIFICATE_BASE64: ${{ secrets.APPLE_CERTIFICATE_BASE64 }}
  APPLE_CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
  APPLE_ID: ${{ secrets.APPLE_ID }}
  APPLE_PASSWORD: ${{ secrets.APPLE_PASSWORD }}
  APPLE_TEAM_ID: ${{ secrets.APPLE_TEAM_ID }}
  
  # Windows
  WINDOWS_CERTIFICATE_BASE64: ${{ secrets.WINDOWS_CERTIFICATE_BASE64 }}
  WINDOWS_CERTIFICATE_PASSWORD: ${{ secrets.WINDOWS_CERTIFICATE_PASSWORD }}
  
  # Linux
  GPG_PRIVATE_KEY: ${{ secrets.GPG_PRIVATE_KEY }}
  GPG_PASSPHRASE: ${{ secrets.GPG_PASSPHRASE }}
```

### Workflow Updates
The build.yml workflow is already configured to handle code signing environment variables. Once certificates are obtained:

1. Add secrets to GitHub repository settings
2. Update workflow to enable signing
3. Test builds on all platforms

## Testing Strategy

### Pre-Production Testing
1. **Development Builds**: Unsigned for internal testing
2. **Staging Builds**: Signed for installation testing
3. **Production Builds**: Fully signed and notarized

### Verification Methods
- **macOS**: `spctl -a -v /path/to/app` (Gatekeeper check)
- **Windows**: `signtool verify /v /pa` (signature verification)
- **Linux**: `dpkg-sig --verify` (package signature check)

## Rollout Plan

### Immediate Actions (Week 1)
1. Apply for Apple Developer Account (if not existing)
2. Research and select Windows certificate provider
3. Generate GPG key for Linux packages

### Setup Phase (Week 2-3)
1. Purchase Windows certificate and complete validation
2. Configure Apple Developer certificates
3. Set up GPG key and test package signing

### Integration Phase (Week 3-4)
1. Update GitHub Actions workflows
2. Test signed builds on all platforms
3. Verify installation flows

### Production Deployment (Week 4+)
1. Deploy signed builds to users
2. Monitor installation success rates
3. Gather user feedback on installation experience

## Maintenance

### Monitoring
- Certificate expiration alerts
- Build failure notifications
- Installation success metrics

### Renewal Process
- Apple: Annual Developer Account renewal
- Windows: Certificate renewal (varies by provider)
- Linux: GPG key rotation (as needed)

## Resources

### Documentation
- [Tauri Code Signing Guide](https://tauri.app/v1/guides/building/code-signing/)
- [Apple Code Signing Documentation](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)
- [Microsoft Authenticode Documentation](https://docs.microsoft.com/en-us/windows/win32/seccrypto/cryptography-tools)

### Tools
- [Keychain Access](https://support.apple.com/guide/keychain-access/) (macOS)
- [SignTool](https://docs.microsoft.com/en-us/windows/win32/seccrypto/signtool) (Windows)
- [GPG Suite](https://gpgtools.org/) (Cross-platform GPG management)