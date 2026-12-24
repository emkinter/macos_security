# visionOS 27.0: Security Configuration - cnssi-1253_moderate (Default)

This guide describes the actions to take when securing a visionOS 27.0 system against the cnssi-1253_moderate security benchmark.

Information System Security Officers and benchmark creators can use this catalog of settings in order to assist them in security benchmark creation. This list is a catalog, not a checklist or benchmark, and satisfaction of every item is not likely to be possible or sensible in many operational scenarios.

**Platform:** visionOS 27.0

**Parent benchmark:** recommended

**Rules:** 57

- Bob Gendler — National Institute of Standards and Technology
- Dan Brodjieski — National Aeronautics and Space Administration
- Allen Golbig — Jamf
- Bob Gendler — National Institute of Standards and Technology
- Dan Brodjieski — National Aeronautics and Space Administration
- Allen Golbig — Jamf
- Rob Lamb — Los Alamos National Laboratory
- Ekkehard Koch




## Contents

- [iCloud](#icloud)
- [Operating System](#operating-system)
- [Password Policy](#password-policy)
- [System Settings](#system-settings)
- [Inherent](#inherent)
- [Permanent Findings](#permanent-findings)
- [Tailoring Decisions](#tailoring-decisions)

## iCloud

This section contains the configuration and enforcement of iCloud and the Apple ID service settings.

> **NOTE:** The check/fix commands outlined in this section _MUST_ be run by a user with with elevated privileges.

### icloud_backup_disabled: Ensure iCloud Backup is set to Disabled

**Rule ID:** `icloud_backup_disabled`

**Mechanism:** Configuration Profile

iCloud backup _MUST_ be disabled if iCloud is not an authorized service.

Apple's iCloud service does not provide an organization with enough control over the storage and access of data, and, therefore, automated backup synchronization _MUST_ be controlled by an organization approved service.

This requirement helps ensure that organizational contact data is managed in accordance with established security, privacy, access-control, and data governance requirements.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowCloudBackup: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 2.3
- **disa.cci:** CCI-001090
- **disa.cmmc:** AC.L1-B.1.III, AC.L2-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7, SC.L2-3.13.4
- **disa.sfr:** FMT_MOF_EXT.1.2 #40
- **nist.800-53r5:** SC-4, AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97421-2


### icloud_drive_disable: Disable iCloud Document Sync

**Rule ID:** `icloud_drive_disable`

**Mechanism:** Configuration Profile

The macOS built-in iCloud document synchronization service _MUST_ be disabled to prevent organizational data from being synchronized to personal or non-approved storage.

Apple's iCloud service does not provide an organization with enough control over the storage and access of data, and, therefore, automated document synchronization _MUST_ be controlled by an organization approved service.

This requirement helps ensure that organizational contact data is managed in accordance with established security, privacy, access-control, and data governance requirements.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowCloudDocumentSync: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12, 8.27
- **cis.controls_v8:** 4.1, 4.8, 15.3
- **disa.cci:** CCI-000381, CCI-001774
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.B, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97422-0


### icloud_keychain_disable: Disable iCloud Keychain Sync

**Rule ID:** `icloud_keychain_disable`

**Mechanism:** Configuration Profile

The system's ability to automatically synchronize a user's passwords to their iCloud account _MUST_ be disabled, unless the organization has explicitly authorized the use of iCloud as a approved password management service.

Apple's iCloud service does not provide an organization with enough control over the storage and access of data and, therefore, password management and synchronization _MUST_ be controlled by an organization approved service.

This requirement helps ensure that organizational contact data is managed in accordance with established security, privacy, access-control, and data governance requirements.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowCloudKeychainSync: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12, 8.27
- **cis.controls_v8:** 4.1, 4.8, 15.3
- **disa.cci:** CCI-001774, CCI-000381
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.B, 3.L.C, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97423-8


### icloud_managed_apps_store_data_disabled: Ensure Managed Apps Storing Data in iCloud is Set to Disabled

**Rule ID:** `icloud_managed_apps_store_data_disabled`

**Mechanism:** Configuration Profile

Managed Apps _MUST_ not store data in iCloud, unless the organization has explicitly authorized the use of iCloud as a approved data management service.

Apple's iCloud service does not provide an organization with enough control over the storage and access of data, and, therefore, automated synchronization _MUST_ be controlled by an organization approved service.

This requirement helps ensure that organizational contact data is managed in accordance with established security, privacy, access-control, and data governance requirements.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowManagedAppsCloudSync: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 2.3
- **disa.cci:** CCI-000097, CCI-000366, CCI-000370
- **disa.cmmc:** AC.L1-B.1.III, AC.L2-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_MOF_EXT.1.2 #40
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97424-6


### icloud_photos_disable: Disable iCloud Photo Library

**Rule ID:** `icloud_photos_disable`

**Mechanism:** Configuration Profile

The built-in Photos.app's connection to Apple's iCloud service _MUST_ be disabled, unless the organization has explicitly authorized the use of iCloud as a approved photo management service.

Apple's iCloud service does not provide an organization with enough control over the storage and access of data, and, therefore, automated photo synchronization _MUST_ be controlled by an organization approved service.

This requirement helps ensure that organizational photo data is managed in accordance with established security, privacy, access-control, and data governance requirements.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowCloudPhotoLibrary: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 4.1, 4.8, 15.3
- **disa.cci:** CCI-000381, CCI-001774
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.B, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97425-3


### icloud_private_relay_disable: Disable iCloud Private Relay

**Rule ID:** `icloud_private_relay_disable`

**Mechanism:** Configuration Profile

Enterprise networks may be required to audit all network traffic by policy, therefore, iCloud Private Relay _MUST_ be disabled.

Network administrators can also prevent the use of this feature by blocking DNS resolution of mask.icloud.com and mask-h2.icloud.com.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowCloudPrivateRelay: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 4.1, 4.8, 15.3
- **disa.cci:** CCI-000381
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 6.L.C, 8.L.A
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97426-1



## Operating System

This section contains the configuration and enforcement of operating system settings.

### os_account_modification_disable: Disable AppleID and Internet Account Modifications

**Rule ID:** `os_account_modification_disable`

**Mechanism:** Configuration Profile

The system _MUST_ disable account modification.

Account modification includes adding additional or modifying internet accounts in Apple Mail, Calendar, Contacts, in the Internet Account System Setting Pane, or the Apple Account System Setting Pane.

This prevents the addition of unauthorized accounts.

> **IMPORTANT:** Some organizations may allow the use and configuration of the built-in Mail.app, Calendar.app, and Contacts.app for organizational communication. Information System Security Officers (ISSOs) may make the risk-based decision not to disable the Internet Accounts System Preference pane to avoid losing this functionality, but they are advised to first fully weigh the potential risks posed to their organization.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowAccountModification: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 4.1, 4.8
- **disa.cci:** CCI-000381
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A, 2.L.B, 3.L.B, 3.L.C
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1)
- **nist.cce:** CCE-97427-9


### os_airdrop_disable: Disable AirDrop

**Rule ID:** `os_airdrop_disable`

**Mechanism:** Configuration Profile

AirDrop _MUST_ be disabled to prevent file transfers to or from unauthorized devices.
AirDrop allows users to share and receive files from other nearby Apple devices.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowAirDrop: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 4.1, 4.8, 6.7
- **disa.cci:** CCI-000213, CCI-000381, CCI-001443
- **disa.cmmc:** AC.L1-3.1.1, AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000300-GPOS-00118, SRG-OS-000080-GPOS-00048, SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A, 4.L.A
- **nist.800-171r3:** 03.01.02, 03.01.20, 03.04.06
- **nist.800-53r5:** AC-3, AC-20, CM-7, CM-7(1)
- **nist.cce:** CCE-97428-7


### os_airdrop_unmanaged_destination_enable: Ensure Treat AirDrop as unmanaged destination is set to Enabled

**Rule ID:** `os_airdrop_unmanaged_destination_enable`

**Mechanism:** Configuration Profile

AirDrop _MUST_ be treated as an unmanaged destination.

#### Configuration profile settings

```yaml
- PayloadContent:
  - forceAirDropUnmanaged: true
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 3.3
- **disa.cci:** CCI-000366, CCI-002008
- **disa.cmmc:** SI.L1-B.1.XIII, AC.L1-B.1.I, AC.L2-3.1.1, AC.L1-B.1.III, AC.L2-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7, AC.L2-3.1.3, MP.L2-3.8.2, SI.L2-3.14.2
- **disa.sfr:** FMT_SMF_EXT.1.1 #47
- **nist.800-53r5:** AC-3, AC-20, CM-7, CM-7(1), MP-2, SC-7(10)
- **nist.cce:** CCE-97429-5


### os_allow_contacts_read_managed_sources_unmanaged_destinations_disable: Ensure Managed Apps Cannot Read Unmanaged Contact Accounts

**Rule ID:** `os_allow_contacts_read_managed_sources_unmanaged_destinations_disable`

**Mechanism:** Configuration Profile

Managed Apps _MUST_ not be allowed to read contacts from unmanaged contact destinations.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowUnmanagedToReadManagedContacts: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **disa.cci:** CCI-000366, CCI-000051, CCI-000370
- **disa.cmmc:** SI.L1-B.1.XIII, AC.L1-B.1.I, AC.L2-3.1.1, AC.L2-3.1.3, MP.L2-3.8.2, SI.L2-3.14.2
- **disa.sfr:** FMT_SMF_EXT.1.1 #42, FDP_ACF_EXT.1.2
- **nist.800-53r5:** AC-3, MP-2, SC-7(10), SC-39
- **nist.cce:** CCE-97430-3


### os_allow_contacts_write_managed_sources_unmanaged_destinations_disable: Ensure Managed Apps Cannot Write to Unmanaged Contact Accounts

**Rule ID:** `os_allow_contacts_write_managed_sources_unmanaged_destinations_disable`

**Mechanism:** Configuration Profile

Managed Apps _MUST_ not be allowed to write contacts to unmanaged contact destinations.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowManagedToWriteUnmanagedContacts: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 3.3
- **disa.cci:** CCI-000366, CCI-000051, CCI-000370
- **disa.cmmc:** SI.L1-B.1.XIII, AC.L1-B.1.I, AC.L2-3.1.1, AC.L2-3.1.3, MP.L2-3.8.2, SI.L2-3.14.2
- **disa.sfr:** FMT_SMF_EXT.1.1 #42, FDP_ACF_EXT.1.2
- **nist.800-53r5:** AC-3, MP-2, SC-7(10), SC-39
- **nist.cce:** CCE-97431-1


### os_allow_documents_managed_sources_unmanaged_destinations_disable: Ensure Allow documents from managed sources in unmanaged destinations is set to Disabled

**Rule ID:** `os_allow_documents_managed_sources_unmanaged_destinations_disable`

**Mechanism:** Configuration Profile

Documents from managed sources _MUST_ not be allowed in unmanaged destinations.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowOpenFromManagedToUnmanaged: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 3.3
- **disa.cci:** CCI-002233, CCI-002530
- **disa.cmmc:** SI.L1-B.1.XIII, AC.L1-B.1.I, AC.L2-3.1.1, AC.L2-3.1.3, MP.L2-3.8.2, SI.L2-3.14.2
- **disa.sfr:** FMT_SMF_EXT.1.1 #42, FDP_ACF_EXT.1.2
- **nist.800-53r5:** AC-3, MP-2, SC-7(10), SC-39
- **nist.cce:** CCE-97432-9


### os_allow_documents_unmanaged_sources_managed_destinations_disable: Ensure Allow documents from unmanaged sources in managed destinations is set to Disabled

**Rule ID:** `os_allow_documents_unmanaged_sources_managed_destinations_disable`

**Mechanism:** Configuration Profile

Documents from unmanaged sources _MUST_ not be allowed in managed destinations.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowOpenFromUnmanagedToManaged: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 3.3
- **disa.cmmc:** SI.L1-B.1.XIII, AC.L1-B.1.I, AC.L2-3.1.1, AC.L2-3.1.3, MP.L2-3.8.2, SI.L2-3.14.2
- **nist.800-53r5:** AC-3, MP-2, SC-7(10), SC-39
- **nist.cce:** CCE-97433-7


### os_allow_enterprise_trust_disabled: Disable Allow Trusting Enterprise Apps

**Rule ID:** `os_allow_enterprise_trust_disabled`

**Mechanism:** Configuration Profile

Forcing all applications to be installed from authorized application repositories can prevent unauthorized and malicious applications from being installed and executed on mobile devices.

Allowing such installations and executions could cause a compromise of data accessible by these unauthorized/malicious applications.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowEnterpriseAppTrust: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.27
- **disa.cci:** CCI-000366
- **disa.cmmc:** CM.L2-3.4.9
- **disa.sfr:** FMT_SMF.1.1 #8
- **nist.800-53r5:** AC-19, SI-7(5), CM-11
- **nist.cce:** CCE-97434-5


### os_authentication_password_autofill_enable: Ensure Require Touch ID / Face ID authentication before AutoFill is set to Enabled

**Rule ID:** `os_authentication_password_autofill_enable`

**Mechanism:** Configuration Profile

Re-authentication _MUST_ be enabled at each Autofill operation.

#### Configuration profile settings

```yaml
- PayloadContent:
  - forceAuthenticationBeforeAutoFill: true
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.27
- **cis.controls_v8:** 3.3
- **disa.cmmc:** AC.L1-B.1.I, AC.L2-3.1.1
- **nist.800-53r5:** AC-3, IA-11
- **nist.cce:** CCE-97435-2


### os_bluetooth_modification_disable: Bluetooth Status Modification Disabled

**Rule ID:** `os_bluetooth_modification_disable`

**Mechanism:** Configuration Profile

The ability to enable or disable Bluetooth _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowBluetoothModification: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **disa.cci:** CCI-000366
- **disa.cmmc:** CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_SMF.1.1 #47
- **hhs.hicp:** 2.L.A, 4.L.A, 4.L.B
- **nist.800-53r5:** CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97436-0


### os_chat_disable: Prevent the Usage of iMessage

**Rule ID:** `os_chat_disable`

**Mechanism:** Configuration Profile

The iOS device _MUST_ be configured to disable iMessage on the device to prevent receiving malicious content via iMessage.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowChat: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **disa.cmmc:** AC.L1-B.1.III, AC.L2-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **nist.800-53r5:** AC-20, CM-7, CM-7(1)
- **nist.cce:** CCE-97438-6


### os_default_browser_modification_disable: Disable Modifying the Default Web Browser Application

**Rule ID:** `os_default_browser_modification_disable`

**Mechanism:** Configuration Profile

The ability to modify the default web browser application _MUST_ be disabled to prevent unauthorized changes to the device's behavior.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowDefaultBrowserModification: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **disa.cmmc:** AU.L2-3.3.3, CM.L2-3.4.1, CM.L2-3.4.2, CM.L2-3.4.6, CM.L2-3.4.7
- **nist.800-53r5:** CM-7, CM-7(1), CM-6
- **nist.cce:** CCE-97439-4


### os_diagnostics_reports_disable: Disable Sending Diagnostic and Usage Data to Apple

**Rule ID:** `os_diagnostics_reports_disable`

**Mechanism:** Configuration Profile

The ability to submit diagnostic data to Apple _MUST_ be disabled.

The information system _MUST_ be configured to provide only essential capabilities. Disabling the submission of diagnostic and usage information will mitigate the risk of unwanted data being sent to Apple.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowDiagnosticSubmission: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 4.8
- **disa.cci:** CCI-001199
- **disa.cmmc:** AC.L1-B.1.III, AC.L2-3.1.20
- **disa.sfr:** FMT_SMF_EXT.1.1 #47a
- **nist.800-53r5:** AC-20, SC-7(10), SI-11
- **nist.cce:** CCE-97440-2


### os_erase_contents_and_settings_disable: Ensure Allow Erase All Content and Settings is set to Disabled

**Rule ID:** `os_erase_contents_and_settings_disable`

**Mechanism:** Configuration Profile

Erase all contents and settings _MUST_ be disabled on institutionally owned devices.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowEraseContentAndSettings: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 4.1
- **disa.cci:** CCI-000366, CCI-000381
- **disa.cmmc:** AU.L2-3.3.3, CM.L2-3.4.1, CM.L2-3.4.2, CM.L2-3.4.6, CM.L2-3.4.7, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_SMF.1.1 #47
- **disa.srg:** SRG-OS-000480-GPOS-00227, SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A
- **nist.800-171r3:** 03.04.06
- **nist.800-53r5:** CM-6, CM-7, CM-7(1)
- **nist.cce:** CCE-97441-0


### os_files_network_drive_access_disable: Ensure Allow Network Drive Access in Files App is Set to Disabled

**Rule ID:** `os_files_network_drive_access_disable`

**Mechanism:** Configuration Profile

Network drive access in Files app _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowFilesNetworkDriveAccess: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 1.2
- **disa.cci:** CCI-000366, CCI-000097, CCI-000370
- **disa.cmmc:** AC.L2-3.1.21
- **disa.sfr:** FMT_SMF_EXT.1.1 #47
- **nist.800-53r5:** AC-20(2)
- **nist.cce:** CCE-97442-8


### os_force_date_and_time_enable: Ensure Force Automatic Date and Time is Set to Enabled

**Rule ID:** `os_force_date_and_time_enable`

**Mechanism:** Configuration Profile

Automatic date and time _MUST_ be enabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - forceAutomaticDateAndTime: true
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.17
- **cis.controls_v8:** 8.4
- **disa.cmmc:** AU.L2-3.3.7
- **nist.800-53r5:** AU-12(1), SC-45(1)
- **nist.cce:** CCE-97443-6


### os_genmoji_disable: Disable Genmoji AI Creation

**Rule ID:** `os_genmoji_disable`

**Mechanism:** Declarative Device Management

Apple Intelligence features such as Genmoji that use off device AI _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowGenmoji: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "AllowGenmoji",
  "ddm_value" : false,
  "declarationtype" : "com.apple.configuration.intelligence.settings"
}
```

#### References

- **disa.cci:** CCI-000381, CCI-001774
- **disa.cmmc:** CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A
- **nist.800-171r3:** 03.04.06
- **nist.800-53r5:** CM-7, CM-7(1)
- **nist.cce:** CCE-97444-4


### os_handoff_disable: Disable Handoff

**Rule ID:** `os_handoff_disable`

**Mechanism:** Configuration Profile

Handoff _MUST_ be disabled.

Handoff allows you to continue working on a document or project when the user switches from one Apple device to another. Disabling Handoff prevents data transfers to unauthorized devices.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowActivityContinuation: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 4.1, 4.8
- **disa.cci:** CCI-000213, CCI-000381, CCI-001443
- **disa.cmmc:** AC.L1-3.1.1, AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000300-GPOS-00118, SRG-OS-000080-GPOS-00048, SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.02, 03.01.20, 03.04.06
- **nist.800-53r5:** AC-3, AC-20, CM-7, CM-7(1)
- **nist.cce:** CCE-97445-1


### os_image_playground_disable: Disable Apple Intelligence Image Playground

**Rule ID:** `os_image_playground_disable`

**Mechanism:** Declarative Device Management

Apple Intelligence features such as Image Playground _MUST_ be disabled due to the fact they use off device AI.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowImagePlayground: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "AllowImagePlayground",
  "ddm_value" : false,
  "declarationtype" : "com.apple.configuration.intelligence.settings"
}
```

#### References

- **disa.cci:** CCI-000381, CCI-001774
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97446-9


### os_image_wand_disable: Disable Apple Intelligence ImageWand

**Rule ID:** `os_image_wand_disable`

**Mechanism:** Declarative Device Management

Apple Intelligence features such as Apple ImageWand _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowImageWand: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "AllowImageWand",
  "ddm_value" : false,
  "declarationtype" : "com.apple.configuration.intelligence.settings"
}
```

#### References

- **disa.cci:** CCI-000366
- **disa.cmmc:** CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_MOF_EXT.1.2 #47
- **nist.800-53r5:** CM-7, CM-7(1)
- **nist.cce:** CCE-97447-7


### os_install_configuration_profile_disable: Ensure Allow Installing Configuration Profiles is Set to Disabled

**Rule ID:** `os_install_configuration_profile_disable`

**Mechanism:** Configuration Profile

Configuration profiles _MUST_ be installed via an organization's MDM.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowUIConfigurationProfileInstallation: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.27
- **cis.controls_v8:** 4.1
- **disa.cmmc:** AU.L2-3.3.3, CM.L2-3.4.1, CM.L2-3.4.2, CM.L2-3.4.5, CM.L2-3.4.6, CM.L2-3.4.7
- **nist.800-171r3:** 03.04.05
- **nist.800-53r5:** CM-5, CM-6, CM-7, CM-7(1)
- **nist.cce:** CCE-97448-5


### os_install_vpn_configuration_disable: Ensure Allow Adding VPN Configurations is Set to Disabled

**Rule ID:** `os_install_vpn_configuration_disable`

**Mechanism:** Configuration Profile

VPN configurations _MUST_ be installed via an organization's MDM.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowVPNCreation: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 12.7
- **disa.cci:** CCI-000366, CCI-000370, CCI-000066
- **disa.cmmc:** AC.L2-3.1.12, AC.L2-3.1.14
- **disa.sfr:** FMT_SMF_EXT.1.1 #3
- **nist.800-53r5:** AC-17, AC-17(1), AC-17(3)
- **nist.cce:** CCE-97449-3


### os_mail_maildrop_disable: Ensure Allow Mail Drop is Set to Disabled

**Rule ID:** `os_mail_maildrop_disable`

**Mechanism:** Configuration Profile

Mail Drop _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - EmailAccountType: EmailTypeIMAP
  - allowMailDrop: false
  PayloadType: com.apple.mail.managed

```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 3.3
- **disa.cci:** CCI-000366, CCI-000370, CCI-002314
- **disa.cmmc:** AC.L1-B.1.I, AC.L2-3.1.1, AC.L1-B.1.III, AC.L2-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_SMF_EXT.1.1 #47
- **nist.800-53r5:** AC-3, AC-20, CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97451-9


### os_mail_move_messages_disable: Ensure Allow User to Move Messages from This Account is Set to Disabled

**Rule ID:** `os_mail_move_messages_disable`

**Mechanism:** Configuration Profile

Mail from institutionally configured mail accounts _MUST_ not be allowed to move to personal mail accounts to prevent data leakage.

#### Configuration profile settings

```yaml
- PayloadContent:
  - EmailAccountType: EmailTypeIMAP
  - PreventMove: true
  PayloadType: com.apple.mail.managed

```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 3.3
- **disa.cci:** CCI-000366, CCI-000370, CCI-000764
- **disa.cmmc:** CM.L2-3.4.6, CM.L2-3.4.7, SC.L2-3.13.4
- **disa.sfr:** FMT_SMF_EXT.1.1 #47
- **nist.800-53r5:** AC-21, CM-7, CM-7(1), SC-4, SC-7(10)
- **nist.cce:** CCE-97452-7


### os_mail_smart_reply_disable: Disable Apple Intelligence Mail Smart Replies

**Rule ID:** `os_mail_smart_reply_disable`

**Mechanism:** Declarative Device Management

Apple Intelligence features such as Mail Smart Replies that use off device AI _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowMailSmartReplies: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "Apps",
  "ddm_value" : {
    "Mail" : {
      "AllowSmartReplies" : false
    }
  },
  "declarationtype" : "com.apple.configuration.intelligence.settings"
}
```

#### References

- **disa.cci:** CCI-000381, CCI-001774
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 1.L.B, 2.L.A, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97453-5


### os_mail_summary_disable: Disable Apple Intelligence Mail Summary

**Rule ID:** `os_mail_summary_disable`

**Mechanism:** Declarative Device Management

Apple Intelligence features such as Apple Mail Summary that use off device AI _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowMailSummary: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "Apps",
  "ddm_value" : {
    "Mail" : {
      "AllowSummary" : false
    }
  },
  "declarationtype" : "com.apple.configuration.intelligence.settings"
}
```

#### References

- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **hhs.hicp:** 1.L.B, 2.L.A, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97454-3


### os_on_device_dictation_enforce: Enforce On Device Dictation

**Rule ID:** `os_on_device_dictation_enforce`

**Mechanism:** Declarative Device Management

The system _MUST_ be configured for on device dictation.

By enforcing on device dictation this will mitigate the risk of unwanted data being sent to Apple.

#### Configuration profile settings

```yaml
- PayloadContent:
  - forceOnDeviceOnlyDictation: true
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "ForceOnDeviceOnlyDictation",
  "ddm_value" : true,
  "declarationtype" : "com.apple.configuration.intelligence.settings"
}
```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 4.1, 4.8
- **disa.cci:** CCI-000381
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97456-8


### os_password_autofill_disable: Disable Password Autofill

**Rule ID:** `os_password_autofill_disable`

**Mechanism:** Configuration Profile

Password Autofill _MUST_ be disabled.

The operating system allows users to save passwords and use the Password Autofill feature in Safari and compatible apps. To protect against malicious users gaining access to the system, this feature _MUST_ be disabled to prevent users from being prompted to save passwords in applications.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowPasswordAutoFill: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 4.1, 4.8
- **disa.cmmc:** CM.L2-3.4.6, CM.L2-3.4.7, IA.L2-3.5.8, IA.L2-3.5.9
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **nist.800-171r3:** 03.04.06
- **nist.cce:** CCE-97457-6


### os_password_sharing_disable: Disable Password Sharing

**Rule ID:** `os_password_sharing_disable`

**Mechanism:** Configuration Profile

Password Sharing _MUST_ be disabled.

The default behavior of the operating system is to allow users to share a password over Airdrop between other macOS and iOS devices. This feature _MUST_ be disabled to prevent passwords from being shared.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowPasswordSharing: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12, 8.27
- **cis.controls_v8:** 4.1, 4.8
- **disa.cmmc:** IA.L2-3.5.8, IA.L2-3.5.9
- **hhs.hicp:** 2.L.A, 3.L.C, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.05.12
- **nist.800-53r5:** IA-5
- **nist.cce:** CCE-97458-4


### os_personalized_advertising_disable: Disable Personalized Advertising

**Rule ID:** `os_personalized_advertising_disable`

**Mechanism:** Configuration Profile

Ad tracking and targeted ads _MUST_ be disabled.

The information system _MUST_ be configured to provide only essential capabilities. Disabling ad tracking ensures that applications and advertisers are unable to track users' interests and deliver targeted advertisements.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowApplePersonalizedAdvertising: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 4.8
- **disa.cmmc:** AC.L1-B.1.III, AC.L2-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **nist.800-53r5:** AC-20, CM-7, CM-7(1)
- **nist.cce:** CCE-97459-2


### os_require_managed_pasteboard_enforce: Ensure Copy/Paste of Data from Managed to Unmanaged Applications is Disabled

**Rule ID:** `os_require_managed_pasteboard_enforce`

**Mechanism:** Configuration Profile

The device _MUST_ be configured to disable copy/paste of data from managed to unmanaged applications.

If 'true', copy and paste functionality respects the 'allowOpenFromManagedToUnmanaged' and 'allowOpenFromUnmanagedToManaged' restrictions.

#### Configuration profile settings

```yaml
- PayloadContent:
  - requireManagedPasteboard: true
  PayloadType: com.apple.applicationaccess

```

#### References

- **bzk.bio:** 8.12
- **disa.cci:** CCI-000366, CCI-000097, CCI-000370
- **disa.sfr:** FMT_SMF_EXT.1.1 #47
- **nist.800-53r5:** AC-23, SC-7(10)
- **nist.cce:** CCE-97460-0


### os_safari_password_autofill_disable: Disable Automatic Completion of Safari Browser Passcodes

**Rule ID:** `os_safari_password_autofill_disable`

**Mechanism:** Configuration Profile

The AutoFill functionality in the Safari web browser allows the user to complete a form that contains sensitive information, such as PII, without previous knowledge of the information. By allowing the use of the AutoFill functionality, an adversary who learns a user's iPhone or iPad passcode, or who otherwise is able to unlock the device, may be able to further breach other systems by relying on the AutoFill feature to provide information unknown to the adversary. By disabling the AutoFill functionality, the risk of an adversary gaining additional information about the device's user or compromising other systems is significantly mitigated.

#### Configuration profile settings

```yaml
- PayloadContent:
  - safariAllowAutoFill: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 4.1, 4.8
- **disa.cci:** CCI-000366, CCI-000370, CCI-000381
- **disa.cmmc:** IA.L2-3.5.8, IA.L2-3.5.9, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_SMF_EXT.1.1 #47
- **nist.800-53r5:** IA-5(13), CM-7, CM-7(1), IA-11, IA-5
- **nist.cce:** CCE-97462-6


### os_safari_reader_summary_disable: Disable Apple Intelligence Safari Reader Summary

**Rule ID:** `os_safari_reader_summary_disable`

**Mechanism:** Declarative Device Management

Apple Intelligence features such as Safari Reader Summary that use off device AI _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowSafariSummary: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "Apps",
  "ddm_value" : {
    "Safari" : {
      "AllowSummary" : false
    }
  },
  "declarationtype" : "com.apple.configuration.intelligence.settings"
}
```

#### References

- **disa.cci:** CCI-000381, CCI-001774
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97464-2


### os_screenshots_disable: Ensure Allow Screenshots and Screen Recording is Set to Disabled

**Rule ID:** `os_screenshots_disable`

**Mechanism:** Configuration Profile

Screenshots and screen recordings _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowScreenShot: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 3.3
- **disa.cci:** CCI-000366
- **disa.cmmc:** CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_MOF_EXT.1.2 #47
- **hhs.hicp:** 2.L.A, 4.L.A, 4.L.B
- **nist.800-53r5:** CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97465-9


### os_show_notification_center_lock_screen_disable: Ensure Show Notification Center in Lock Screen is Set to Disabled

**Rule ID:** `os_show_notification_center_lock_screen_disable`

**Mechanism:** Configuration Profile

Notification Center _MUST_ be disabled in the lock screen.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowLockScreenNotificationsView: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **cis.controls_v8:** 4.3
- **disa.cci:** CCI-000060
- **disa.cmmc:** AC.L2-3.1.10
- **disa.sfr:** FMT_SMF_EXT.1.1 #18
- **nist.800-53r5:** AC-11(1), CM-6, CM-7
- **nist.cce:** CCE-97450-1


### os_user_ui_app_installation_prohibit: Prohibit User Installation of Software from App Store

**Rule ID:** `os_user_ui_app_installation_prohibit`

**Mechanism:** Configuration Profile

Users _MUST_ not be allowed to install software from App Store.

Allowing regular users to install software, without explicit privileges, presents
the risk of untested and potentially malicious software being installed on the system.
Explicit privileges (escalated or administrative privileges) provide the regular
user with explicit capabilities and control that exceeds the rights of a regular
user.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowUIAppInstallation: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **nist.800-53r5:** CM-11(2)
- **nist.cce:** CCE-97468-3


### os_writing_tools_disable: Disable Apple Intelligence Writing Tools

**Rule ID:** `os_writing_tools_disable`

**Mechanism:** Declarative Device Management

Apple Intelligence features such as writing tools that use off device AI _MUST_ be disabled.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowWritingTools: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "AllowWritingTools",
  "ddm_value" : false,
  "declarationtype" : "com.apple.configuration.intelligence.settings"
}
```

#### References

- **disa.cci:** CCI-000381, CCI-001774
- **disa.cmmc:** AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, AC-20(1), CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97469-1



## Password Policy

This section contains the configuration and enforcement of settings pertaining to password policies in macOS.

> **NOTE:** The check/fix commands outlined in this section _MUST_ be run by a user with elevated privileges.

> **IMPORTANT:** The password policy recommendations in the NIST 800-53 (Rev 5) and NIST 800-63B state that complexity rules should be organizationally defined. The values defined are based off of common complexity values. But your organization may define its own password complexity rules.

> **NOTE:** The settings outlined in this section adhere to the recommendations provided in this document for systems that utilize passwords for local accounts. If systems are integrated with a directory service, local password policies should align with domain password policies to the fullest extent feasible.

### pwpolicy_account_lockout_enforce: Limit Consecutive Failed Login Attempts to 8

**Rule ID:** `pwpolicy_account_lockout_enforce`

**Mechanism:** Declarative Device Management

> **Tailored:** Organization-defined value changed from 6 to 8

The system _MUST_ be configured to limit the number of failed login attempts to a maximum of 8. When the maximum number of failed attempts is reached, the system _MUST_ prevent logins for a period of time after.

This rule protects against malicious users attempting to gain access to the system via brute-force hacking methods.

#### Configuration profile settings

```yaml
- PayloadContent:
  - maxFailedAttempts: 8
  PayloadType: com.apple.mobiledevice.passwordpolicy

```

#### Declarative management settings

```json
{
  "ddm_key" : "MaximumFailedAttempts",
  "ddm_value" : 8,
  "declarationtype" : "com.apple.configuration.passcode.settings"
}
```

#### References

- **cis.controls_v8:** 6.2
- **disa.cci:** CCI-000044, CCI-002238
- **disa.cmmc:** AC.L2-3.1.8
- **disa.srg:** SRG-OS-000329-GPOS-00128, SRG-OS-000021-GPOS-00005
- **nist.800-171r3:** 03.01.08
- **nist.800-53r5:** AC-7
- **nist.cce:** CCE-97470-9


### pwpolicy_force_pin_enable: Ensure Force Pin is Set to Enabled

**Rule ID:** `pwpolicy_force_pin_enable`

**Mechanism:** Declarative Device Management

Passwords provide a form of access control that prevents unauthorized individuals from accessing computing resources and sensitive data. Passwords may also be a source of entropy for generation of key encryption or data encryption keys. If a password is not required to access data, this data is accessible to any adversary who obtains physical possession of the device. Requiring that a password be successfully entered before the mobile device data is unencrypted mitigates this risk.

Note: MDF PP v2.0 requires a Password Authentication Factor and requires management of its length and complexity. It leaves open whether the existence of a password is subject to management. This requirement addresses the configuration to require a password, which is critical to the cybersecurity posture of the device.

#### Configuration profile settings

```yaml
- PayloadContent:
  - forcePIN: true
  PayloadType: com.apple.mobiledevice.passwordpolicy

```

#### Declarative management settings

```json
{
  "ddm_key" : "RequirePasscode",
  "ddm_value" : true,
  "declarationtype" : "com.apple.configuration.passcode.settings"
}
```

#### References

- **bzk.bio:** 5.17, 8.01, 8.24
- **disa.cci:** CCI-001199
- **disa.cmmc:** MP.L2-3.8.6, SC.L2-3.13.16, MP.L2-3.8.6
- **disa.sfr:** FIA_UAU_EXT.1.1
- **nist.800-53r5:** SC-28
- **nist.cce:** CCE-97471-7


### pwpolicy_history_enforce: Prohibit Password Reuse for a Minimum of 5 Generations

**Rule ID:** `pwpolicy_history_enforce`

**Mechanism:** Declarative Device Management

The device _MUST_ be configured to enforce a password history of at least 5 previous passwords when a password is created.

This rule ensures that users are not allowed to re-use a password that was used in any of the 5 previous password generations.

Limiting password reuse protects against malicious users attempting to gain access to the system via brute-force hacking methods.

#### Configuration profile settings

```yaml
- PayloadContent:
  - pinHistory: 5
  PayloadType: com.apple.mobiledevice.passwordpolicy

```

#### Declarative management settings

```json
{
  "ddm_key" : "PasscodeReuseLimit",
  "ddm_value" : 5,
  "declarationtype" : "com.apple.configuration.passcode.settings"
}
```

#### References

- **cis.controls_v8:** 5.2
- **disa.cci:** CCI-000200
- **disa.cmmc:** IA.L2-3.5.7, IA.L2-3.5.8, IA.L2-3.5.9
- **disa.srg:** SRG-OS-000077-GPOS-00045, SRG-OS-000775-GPOS-00230
- **hhs.hicp:** 2.L.A, 3.L.C
- **nist.800-171r3:** 03.05.07
- **nist.800-53r5:** IA-5(1)
- **nist.cce:** CCE-97472-5


### pwpolicy_max_grace_period_enforce: Ensure Maximum Grace Period for Device Lock is Set to Immediately

**Rule ID:** `pwpolicy_max_grace_period_enforce`

**Mechanism:** Declarative Device Management

The iOS grace period for device lock _MUST_ be configured to 0 minutes.

#### Configuration profile settings

```yaml
- PayloadContent:
  - maxGracePeriod: 0
  PayloadType: com.apple.mobiledevice.passwordpolicy

```

#### Declarative management settings

```json
{
  "ddm_key" : "MaximumGracePeriodInMinutes",
  "ddm_value" : 0,
  "declarationtype" : "com.apple.configuration.passcode.settings"
}
```

#### References

- **cis.controls_v8:** 4.3
- **disa.cci:** CCI-000057
- **disa.cmmc:** AC.L2-3.1.10
- **disa.sfr:** FMT_SMF_EXT.1.1 #2a
- **nist.800-53r5:** AC-11, IA-11
- **nist.cce:** CCE-97473-3


### pwpolicy_max_inactivity_enforce: Ensure Maximum Auto-Lock is Set to 2 Minutes or Less

**Rule ID:** `pwpolicy_max_inactivity_enforce`

**Mechanism:** Configuration Profile

The iOS or visionOS _MUST_ be configured to auto-lock after 2 minutes.

#### Configuration profile settings

```yaml
- PayloadContent:
  - maxInactivity: 2
  PayloadType: com.apple.mobiledevice.passwordpolicy

```

#### References

- **cis.controls_v8:** 4.3
- **disa.cci:** CCI-000057
- **disa.cmmc:** AC.L2-3.1.10
- **disa.sfr:** FMT_SMF_EXT.1.1 #2b
- **nist.800-53r5:** AC-11, IA-11
- **nist.cce:** CCE-97474-1


### pwpolicy_minimum_length_enforce: Require a Minimum Password Length of 6 Characters

**Rule ID:** `pwpolicy_minimum_length_enforce`

**Mechanism:** Declarative Device Management

The operating system _MUST_ be configured to require a minimum of 6 characters be used when a password is created.

This rule enforces password complexity by requiring users to set passwords that are less vulnerable to malicious users.

> **NOTE:** To comply with Executive Order 14028, "Improving the Nation's Cybersecurity", OMB M-22-09, "Moving the U.S. Government Toward Zero Trust Cybersecurity Principles", and NIST SP-800-63b, "Digital Identity Guidelines: Authentication and Lifecycle Management" federal, military, and intelligence communities must adopt the following configuration settings. Password policies must not require the use of complexity policies such as upper characters, lower characters, or special characters. Password policies must also not require the use of regular rotation. Password policies should define a minimum length. Multifactor authentication should be used where ever possible.

#### Configuration profile settings

```yaml
- PayloadContent:
  - minLength: 6
  PayloadType: com.apple.mobiledevice.passwordpolicy

```

#### Declarative management settings

```json
{
  "ddm_key" : "MinimumLength",
  "ddm_value" : 6,
  "declarationtype" : "com.apple.configuration.passcode.settings"
}
```

#### References

- **bzk.bio:** 5.17.03, 5.17
- **cis.controls_v8:** 5.2
- **disa.cci:** CCI-000205, CCI-004066
- **disa.cmmc:** IA.L2-3.5.7, IA.L2-3.5.8, IA.L2-3.5.9
- **disa.srg:** SRG-OS-000078-GPOS-00046
- **hhs.hicp:** 2.L.A, 3.L.C
- **nist.800-171r3:** 03.05.07
- **nist.800-53r5:** IA-5(1)
- **nist.cce:** CCE-97475-8


### pwpolicy_simple_sequence_disable: Prohibit Repeating, Ascending, and Descending Character Sequences

**Rule ID:** `pwpolicy_simple_sequence_disable`

**Mechanism:** Declarative Device Management

The system _MUST_ be configured to prohibit the use of repeating, ascending, and descending character sequences when a password is created.

This rule enforces password complexity by requiring users to set passwords that are less vulnerable to malicious users.

> **NOTE:** To comply with Executive Order 14028, “Improving the Nation's Cybersecurity”, OMB M-22-09, “Moving the U.S. Government Toward Zero Trust Cybersecurity Principles”, and NIST SP-800-63b, “Digital Identity Guidelines: Authentication and Lifecycle Management” federal, military, and intelligence communities must adopt the following configuration settings. Password policies must not require the use of complexity policies such as upper characters, lower characters, or special characters. Password policies must also not require the use of regular rotation. Password policies should define a minimum length. Multifactor authentication should be used where ever possible.

> **NOTE:** pwpolicy_simple_sequence_disable prevents use of passwords which are regularly found in compromised password lists.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowSimple: false
  PayloadType: com.apple.mobiledevice.passwordpolicy

```

#### Declarative management settings

```json
{
  "ddm_key" : "RequireComplexPasscode",
  "ddm_value" : true,
  "declarationtype" : "com.apple.configuration.passcode.settings"
}
```

#### References

- **bzk.bio:** 5.17
- **cis.controls_v8:** 5.2
- **disa.cmmc:** IA.L2-3.5.7, IA.L2-3.5.8, IA.L2-3.5.9
- **hhs.hicp:** 2.L.A, 3.L.C
- **nist.800-171r3:** 03.05.07
- **nist.800-53r5:** IA-5(1)
- **nist.cce:** CCE-97476-6



## System Settings

This section contains the configuration and enforcement of the settings within the macOS System Settings application.

> **NOTE:** The check/fix commands outlined in this section _MUST_ be run by a user with elevated privileges.

### system_settings_biometric_disable: Disable TouchID/OpticID for Unlocking the Device

**Rule ID:** `system_settings_biometric_disable`

**Mechanism:** Configuration Profile

TouchID and OpticID enables the ability to unlock an Apple device with a user's fingerprint or iris.

TouchID _MUST_ be disabled for "Unlocking your Mac" on all macOS devices that are capable of using Touch ID. OpticID _MUST_ be disabled for "Unlocking your device" on all devices that are capable of using OpticID.

The system _MUST_ remain locked until the user establishes access using an authorized identification and authentication method.

> **NOTE:** TouchID and OpticID is not an approved biometric authenticator for US Federal Government usage as it has not been verified to meet the strength requirements outlined in NIST SP 800-63.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowFingerprintForUnlock: false
  PayloadType: com.apple.applicationaccess

```

#### References

- **disa.cci:** CCI-000056
- **disa.cmmc:** AC.L2-3.1.10
- **disa.srg:** SRG-OS-000028-GPOS-00009
- **hhs.hicp:** 3.L.A, 3.L.B, 2.L.B
- **nist.800-171r3:** 03.05.12
- **nist.800-53r5:** IA-5
- **nist.cce:** CCE-97477-4


### system_settings_external_intelligence_disable: Disable External Intelligence Integrations

**Rule ID:** `system_settings_external_intelligence_disable`

**Mechanism:** Declarative Device Management

The external intelligence integration feature of Apple Intelligence allows information to be downloaded from the device and processed by an external application in the cloud.

Integration with external intelligence systems _MUST_ be disabled unless approved by the organization. Disabling external intelligence integration will mitigate the risk of data being sent to unapproved third party.

The information system _MUST_ be configured to provide only essential capabilities.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowExternalIntelligenceIntegrations: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "Enabled",
  "ddm_value" : false,
  "declarationtype" : "com.apple.configuration.external-intelligence.settings"
}
```

#### References

- **cis.controls_v8:** 4.1, 4.8, 15.3
- **disa.cci:** CCI-000381, CCI-000366
- **disa.cmmc:** AC.L1-B.1.III, AC.L1-3.1.20, AU.L2-3.3.3, CM.L2-3.4.1, CM.L2-3.4.2, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_MOF_EXT.1.2 #47
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A, 4.L.A
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** AC-20, CM-7, CM-7(1)
- **nist.cce:** CCE-97478-2


### system_settings_external_intelligence_sign_in_disable: Disable External Intelligence Integration Sign In

**Rule ID:** `system_settings_external_intelligence_sign_in_disable`

**Mechanism:** Declarative Device Management

The ability to sign into an external intelligence systems _MUST_ be disabled unless approved by the organization. Disabling external intelligence integration will mitigate the risk of data being sent to unapproved third party.

The information system _MUST_ be configured to provide only essential capabilities.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowExternalIntelligenceIntegrationsSignIn: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "AllowSignIn",
  "ddm_value" : false,
  "declarationtype" : "com.apple.configuration.external-intelligence.settings"
}
```

#### References

- **bzk.bio:** 8.12
- **cis.controls_v8:** 4.1, 4.8, 15.3
- **disa.cci:** CCI-000381, CCI-000366
- **disa.cmmc:** AC.L1-B.1.III, AC.L1-3.1.20, AU.L2-3.3.3, CM.L2-3.4.1, CM.L2-3.4.2, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_MOF_EXT.1.2 #47
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A, 3.L.C, 4.L.A
- **nist.800-171r3:** 03.01.20, 03.04.06
- **nist.800-53r5:** CM-6, AC-20, CM-7, CM-7(1)
- **nist.cce:** CCE-97479-0


### system_settings_siri_ai_disable: Disable Siri AI

**Rule ID:** `system_settings_siri_ai_disable`

**Mechanism:** Declarative Device Management

Support for Siri and Siri AI is non-essential and _MUST_ be disabled to prevent organizational data from being synchronized to Apple servers.

Apple's Siri service does not provide an organization with enough control over the storage and access of data, and, therefore, automated synchronization _MUST_ be controlled by an organization approved service. Apple Intelligence features such as Siri AI that use off device AI _MUST_ be disabled.

The information system _MUST_ be configured to provide only essential capabilities.

> **NOTE:** Apple officially supports installation through DDM of this configuration, however installation using a mobileconfig profile with the domain of com.apple.ironwood.support with the key allowSiri3489 will also block the use of SiriAI.

> **NOTE:** Disabling the use of SiriAI may also disable the use of other Apple Intelligence features that use SiriAI.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowSiri3489: false
  PayloadType: com.apple.ironwood.support

```

#### Declarative management settings

```json
{
  "ddm_key" : "AllowSiriAI",
  "ddm_value" : false,
  "declarationtype" : "com.apple.configuration.siri.settings"
}
```

#### References

- **cis.controls_v8:** 4.1, 4.8
- **disa.cci:** CCI-000381, CCI-001774
- **disa.cmmc:** AC.L1-B.1.III, AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_MOF_EXT.1.2 #47
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A, 4.L.A, 4.L.B
- **nist.800-171r3:** 03.01.20, 03.04.06, 03.04.08
- **nist.800-53r5:** AC-20, CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97480-8


### system_settings_siri_disable: Disable Siri

**Rule ID:** `system_settings_siri_disable`

**Mechanism:** Declarative Device Management

Support for Siri is non-essential and _MUST_ be disabled to prevent organizational data from being synchronized to Apple servers.

Apple's Siri service does not provide an organization with enough control over the storage and access of data, and, therefore, automated synchronization _MUST_ be controlled by an organization approved service.

The information system _MUST_ be configured to provide only essential capabilities.

> **NOTE:** Disabling the use of Siri also disables the use of Siri AI and other Apple Intelligence features that use Siri.

#### Configuration profile settings

```yaml
- PayloadContent:
  - allowAssistant: false
  PayloadType: com.apple.applicationaccess

```

#### Declarative management settings

```json
{
  "ddm_key" : "Enabled",
  "ddm_value" : false,
  "declarationtype" : "com.apple.configuration.siri.settings"
}
```

#### References

- **cis.controls_v8:** 4.1, 4.8
- **disa.cci:** CCI-000381, CCI-001774
- **disa.cmmc:** AC.L1-B.1.III, AC.L1-3.1.20, CM.L2-3.4.6, CM.L2-3.4.7
- **disa.sfr:** FMT_MOF_EXT.1.2 #47
- **disa.srg:** SRG-OS-000095-GPOS-00049
- **hhs.hicp:** 2.L.A
- **nist.800-171r3:** 03.01.20, 03.04.06, 03.04.08
- **nist.800-53r5:** AC-20, CM-7, CM-7(1), SC-7(10)
- **nist.cce:** CCE-97481-6



## Inherent

This section reviews the controls that are built-in to macOS, and cannot be configured out of compliance.

### os_secure_enclave: Protected Storage for Cryptographic Keys

**Rule ID:** `os_secure_enclave`

**Mechanism:** Inherent

A system _IS_ configured to provide protected storage for cryptographic keys either by hardware protected key store or an organizationally defined safeguard.

Macs with Apple Silicon or T2 processors provide protected storage for cryptographic keys via the secure enclave.

[https://support.apple.com/guide/security/secure-enclave-sec59b0b31ff/1/web/1](https://support.apple.com/guide/security/secure-enclave-sec59b0b31ff/1/web/1)

> **NOTE:** This will only return a proper result on a T2 or Apple Silicon Macs.

> **NOTE:** All iOS/iPadOS and visionOS devices meet this requirement.

#### References

- **bzk.bio:** 8.01, 8.01.01
- **disa.cmmc:** SC.L2-3.13.10
- **disa.srg:** SRG-OS-000404-GPOS-00183, SRG-OS-000405-GPOS-00184
- **hhs.hicp:** 3.L.C
- **nist.800-53r5:** SC-28(3)
- **nist.cce:** CCE-97482-4



## Permanent Findings

This section contains the controls that are defined in NIST 800-53 revision 5 but are unable to be configured natively within macOS. It is recommended to implement a third-party solution to meet the controls in this section.

### os_secure_name_resolution: Secure Name Address Resolution Service

**Rule ID:** `os_secure_name_resolution`

**Mechanism:** Permanent

The information system requests and performs data origin authentication and data integrity verification on the name/address resolution responses the system receives from authoritative sources.

> **NOTE:** macOS supports encrypted DNS settings with the com.apple.dnsSettings.managed payload, however, the system must be integrated with a DNS server that supports encrypted DNS. [https://developer.apple.com/documentation/devicemanagement/dnssettings](https://developer.apple.com/documentation/devicemanagement/dnssettings)

> **NOTE:** The technology does not support this requirement. This is an applicable-does not meet finding.

#### References

- **cis.controls_v8:** 4.9
- **hhs.hicp:** 6.L.C
- **nist.800-53r5:** SC-21
- **nist.cce:** CCE-97483-2



## Tailoring Decisions

This baseline differs from its source in 1 rule.

### pwpolicy_account_lockout_enforce: Limit Consecutive Failed Login Attempts to 8

**Status:** Modified

- Organization-defined value changed from 6 to 8

_No decision record._



