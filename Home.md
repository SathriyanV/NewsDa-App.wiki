## Make File Updates

To add Provisioning profile details and Account details as param with the Make file commands, we need to follow two steps.

* Archiving Process
* Exporting Process

***

### Archiving Process

**Use** the archiving command below to archive the build.

```shell
$ xcodebuild \
    clean \
    archive \
    -workspace BranchApp.xcworkspace \
    -scheme BranchApp \
    -allowProvisioningUpdates \
    -authenticationKeyPath ./Build/AuthKey_W5WFFQWZ85.p8 \
    -authenticationKeyID "W5WFFQWZ855" \
    -authenticationKeyIssuerID "69a6de89-fa65-47e3-e053-5b8c7c11a4d10" \
    -archivePath ./Build/Archive/BranchApp.xcarchive
```

  * **clean**: Command to clean the project folder
  * **archive**: Command to generate an archive file
  * **workspace**: Choose the workspace file
  * **scheme**: Choose the scheme
  * **allowProvisioningUpdates**: Allow xcodebuild to communicate with the Apple Developer website. Requires a developer account to have been added in Xcode's Accounts preference pane or an App Store Connect authentication key to be specified via the -authenticationKeyPath, -authenticationKeyID, and - authenticationKeyIssuerID parameters.
  * **authenticationKeyPath**: specifies the path to an authentication key issued by App Store Connect. If specified, xcodebuild will authenticate with the Apple Developer website using this credential. The -authenticationKeyID and - authenticationKeyIssuerID parameters are required.
  * **authenticationKeyID**: specifies the key identifier associated with the App Store Connect authentication key at -authenticationKeyPath. This string can be in the users and access details for your provider at "https://appstoreconnect.apple.com".
  * **authenticationKeyIssuerID**: specifies the App Store Connect issuer identifier associated with the authentication key at -authenticationKeyPath. This string can be in the users and access details for your provider at "https://appstoreconnect.apple.com".
  * **archivePath**: Location to store archived file

### To generate the App Store Connect authentication key

  * Log in to the App Store Connect
  * Navigate to Keys section under Users and Access
  * Select App Store Connect API
  * Create a new API key
  * Download the newly generated key. Copy Issuer ID and Key ID
  * Update the copied details and downloaded key path to the above command

<img width="1510" alt="1" src="https://user-images.githubusercontent.com/45495777/160229734-aab80dd1-1db9-4afb-80b2-f8afb178b5ce.png">

***

## Exporting Process

The exporting process has two different methods

  * Automatic exporting
      * Xcode will take care of the signing and exporting methods 
  * Manual exporting
      * We can specify the signing certificate and exporting methods as we need

### Automatic exporting

Use the below command to export using the automatic signing method

Xcode will use the credentials we used above to update the Provisioning profile and Signing certificate

```shell
$ xcodebuild \
    -exportArchive \
    -archivePath ./Arhive/BranchApp.xcarchive \
    -exportPath ./Desktop/Build \
    -exportOptionsPlist ./Desktop/Arhive/BranchApp.xcarchive/info.plist
```

  * **exportArchive**: Command to generate .ipa from the archived file
  * **archivePath**: Location of the Archived file
  * **exportPath**: Specify the location to store the exported .ipa file
  * **exportOptionsPlist**: A plist file with export options to export .ipa

The screenshot below shows the exportOptionsPlist of the automatic signing process.

<img width="735" alt="2" src="https://user-images.githubusercontent.com/45495777/160229970-ef93ce1e-9bc6-4abe-8fc1-5cf06b671ce3.png">

### Manual exporting

Use the below command to export using the manual signing method

Here the Xcode will use the Provisioning profile and Signing certificate we provided in the custom export options plist file

```shell
$ xcodebuild \
    -exportArchive \
    -archivePath ./Desktop/Arhive/BranchApp.xcarchive \
    -exportPath ./Desktop/Build \
    -exportOptionsPlist ./Desktop/ExportOptions.plist
```

  * **exportArchive**: Command to generate .ipa from the archived file
  * **archivePath**: Location of the Archived file
  * **exportPath**: Specify the location to store the exported .ipa file
  * **exportOptionsPlist**: A plist file with export options to export .ipa

### The manual signing process requires the following steps to follow

Create new Provisional profile from Apple Developer website

  * Log in to the Apple developer portal
  * Navigate to the Profile section under Certificates, Identifiers and Profiles.
  * Click the Profile add button

<img width="740" alt="3" src="https://user-images.githubusercontent.com/45495777/160230087-1a9573a2-8dd0-41ad-8e13-cf99e05c595c.png">


  * Select the distribution type and click continue

<img width="735" alt="4" src="https://user-images.githubusercontent.com/45495777/160230122-1436b990-ee87-48b6-a8f6-129cd5309d2c.png">


  * Select the App Bundle ID in the dropdown and click continue

<img width="738" alt="5" src="https://user-images.githubusercontent.com/45495777/160230148-988acf95-97c5-4bd2-9c35-ec95ebc442b8.png">


  * Select the Distribution certificate (Used for signing the .ipa file)

    **Note: Please make sure that the selected distribution certificate is available locally in your keychain**

<img width="736" alt="6" src="https://user-images.githubusercontent.com/45495777/160230251-a559a5e7-1533-477b-a347-84ac953e7187.png">


  * Click continue and update the Profile name.
  * Click generate. Copy profile UUID and Download the Profile locally to your machine.
  * Double click the Provisional profile and Developer certificate to add it to the Keychain.
  * Update the new Provisioning profile and Certificate details in the new exportOptionsPlist file as shown below

<img width="737" alt="7" src="https://user-images.githubusercontent.com/45495777/160230308-c1114331-8a04-432a-b50b-88269958f3a9.png">


  * Once everything is updated run the Manual Export command given above

After running the script Codesign will ask for Keychain access. Please enter the system password or Keychain password (if you have one) and click always allow. By clicking always-allow it will not ask next time for keychain access.

<img width="736" alt="8" src="https://user-images.githubusercontent.com/45495777/160230414-78560882-2d1a-4f69-b3bd-e2e61c6baded.png">

All the commands above are updated as a Makefile. The screenshot of the makefile command is given below.

```shell

start_build:
  $(MAKE) build
  $(MAKE) archive
  $(MAKE) export_ipa

build:
  $ xcodebuild \
      -workspace BranchApp.xcworkspace \
      -scheme BranchApp
	
archive:
  $ xcodebuild \
      clean \
      archive \
      -workspace BranchApp.xcworkspace \
      -scheme BranchApp \
      -allowProvisioningUpdates \
      -authenticationKeyPath ./Build/AuthKey_W5WFFQWZ85.p8 \
      -authenticationKeyID "W5WFFQWZ855" \
      -authenticationKeyIssuerID "69a6de89-fa65-47e3-e053-5b8c7c11a4d10" \
      -archivePath ./Build/Archive/BranchApp.xcarchive

export_ipa:
  $ xcodebuild \
      -exportArchive \
      -archivePath ./Build/Archive/BranchApp.xcarchive \
      -exportPath ./Build/AdHoc \
      -exportOptionsPlist ./Build/Archive/BranchApp.xcarchive/info.plist

```

## Issues Faced

While manually signing the .ipa file do not forget to download and add the Distribution certificate to the keychain. Otherwise, you will receive the error below.

![9](https://user-images.githubusercontent.com/45495777/160230669-832eb395-728d-4b79-ba23-76157029519f.png)

