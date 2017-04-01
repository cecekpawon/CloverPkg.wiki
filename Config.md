```
ACPI
  DisabledAML                   Array String
  DropTables                    Array
    Length                      Integer
    Signature                   String
    TableId                     String
  DSDT
    Debug                       Boolean
    DropOEM_DSM                 Integer / Dict
      ATI                       Boolean
      Firewire                  Boolean
      HDA                       Boolean
      HDMI                      Boolean
      IDE                       Boolean
      IntelGFX                  Boolean
      LAN                       Boolean
      LPC                       Boolean
      NVidia                    Boolean
      SATA                      Boolean
      SmBUS                     Boolean
      USB                       Boolean
      WIFI                      Boolean
    FixMask                     Integer
    Fixes
      AddHDMI_8000000           Boolean
      AddIMEI_80000             Boolean
      AddMCHC_0008              Boolean
      AddPNLF_1000000           Boolean
      FIX_INTELGFX_100000       Boolean
      FixAirport_4000           Boolean
      FixDisplay_0100           Boolean
      FixHDA_8000               Boolean
      FixLAN_2000               Boolean
    Name                        String
    Patches                     Array
      Comment                   String
      Disabled                  Boolean
      Find                      Data
      Replace                   Data
      Wildcard                  Integer / HexString
    ReuseFFFF                   Boolean
  SortedOrder                   Array String
  SSDT
    DoubleFirstState            Boolean
    DropMCFG                    Boolean
    DropOem                     Boolean
    EnableC2                    Boolean
    EnableC4                    Boolean
    EnableC6                    Boolean
    EnableC7                    Boolean
    Generate                    Boolean / Dict
      CStates                   Boolean
      PStates                   Boolean
    MaxMultiplier               Integer
    MinMultiplier               Integer
    PluginType                  Integer
    smartUPS                    Boolean

Boot
  Arguments                     String
  Debug                         Boolean
  DefaultLoader                 String
  DefaultVolume                 String
  Fast                          Boolean
  NeverHibernate                Boolean
  NoEarlyProgress               Boolean
  Timeout                       Integer
  XMPDetection                  Boolean / String / Integer

CPU
  BusSpeedkHz                   Integer
  FrequencyMHz                  Integer
  Latency                       Integer
  QEMU                          Boolean
  QPI                           Integer
  TurboDisable                  Boolean
  Type                          Integer
  UseARTFrequency               Boolean

Devices
  AddProperties                 Array
    Device                      String
    Key                         String
    Value                       String / Integer / Data
  Arbitrary                     Array
    Comment                     String
    CustomProperties            Array
      Key                       String
      Value                     String / Integer / Data
    PciAddr                     String
  Audio
    Inject                      Integer / String
  DeviceProperties              Dict
    Disabled                    Boolean
    Properties                  String
  FakeID                        Dict
    ATI                         String
    IntelGFX                    String
    LAN                         String
    NVidia                      String
    WIFI                        String
  NoDefaultProperties           Boolean
  SetIntelBacklight             Boolean
  UseIntelHDMI                  Boolean

Graphics
  Inject                        Boolean / Dict
    ATI                         Boolean
    Intel                       Boolean
    NVidia                      Boolean
  BootDisplay                   Integer
  CustomEDID                    Data
  display-cfg                   String
  DualLink                      Integer
  FBName                        String
  LoadVBios                     Boolean
  NVCAP                         String
  NvidiaSingle                  Boolean
  ig-platform-id                HexString
  snb-platform-id               HexString
  VideoPorts                    Integer
  VRAM                          Integer

GUI
  Custom                        Dict
    Entries                     Array
      AddArguments              String
      Arguments                 String
      CommonSettings            Boolean
      Disabled                  Boolean
      DriveImage                String
      DriveImageData            Data
      FullTitle                 String
      Hidden                    String / Boolean
      Hotkey                    String
      Image                     String
      ImageData                 Data
      InjectKexts               String / Boolean
      NoCaches                  Boolean
      Path                      String
      Settings                  String
      SubEntries                Boolean / Array
      Title                     String
      Type                      String
      Volume                    String
      VolumeType                String / Array
  Hide                          Array String
  Scan                          Boolean / Dict
    Entries                     Boolean
    Tool                        Boolean
    Linux                       Boolean
    Android                     Boolean
    Tool                        Array
      Arguments                 String
      Disabled                  Boolean
      FullTitle                 String
      Hidden                    String / Boolean
      Hotkey                    String
      Image                     String
      ImageData                 Data
      Path                      String
      Title                     String
      Volume                    String
      VolumeType                String / Array
  ScreenResolution              String
  TextOnly                      Boolean
  Theme                         String
  DarwinDiskTemplate            String
  DarwinRecoveryDiskTemplate    String
  DarwinInstallerDiskTemplate   String
  LinuxDiskTemplate             String
  WindowsDiskTemplate           String

Patches
  AsusAICPUPM                   Boolean
  ATIConnectorsController       String
  ATIConnectorsData             Data / HexString
  ATIConnectorsPatch            Data / HexString
  Debug                         Boolean
  FakeCPUID                     Integer / HexString
  ForceKextsToLoad              String Array
  KernelPm                      Boolean
  KernelToPatch                 Array
    Comment                     String
    Disabled                    Boolean
    Find                        Data / HexString
    Replace                     Data / HexString
    MatchBuild                  String, Commas
    MatchOS                     String, Commas
    Wildcard                    Integer / HexString
  KextsToPatch                  Array
    Name                        String
    Comment                     String
    Disabled                    Boolean
    Find                        Data / HexString
    Replace                     Data / HexString
    IsPlistPatch                Boolean
    MatchBuild                  String, Commas
    MatchOS                     String, Commas
    Wildcard                    Integer / HexString
  BooterToPatch                 Array
    Comment                     String
    Disabled                    Boolean
    Find                        Data / HexString
    Replace                     Data / HexString
    MatchOS                     String, Commas
    Wildcard                    Integer / HexString

RtVariables
  BooterConfig                  Integer
  CsrActiveConfig               Integer
  MLB                           String
  ROM                           String

SMBIOS
  BiosReleaseDate               String
  BiosVendor                    String
  BiosVersion                   String
  Board-ID                      String
  BoardManufacturer             String
  BoardSerialNumber             String
  BoardType                     String
  BoardVersion                  String
  ChassisAssetTag               String
  ChassisManufacturer           String
  ChassisType                   Integer
  Family                        String
  FirmwareFeatures              Integer
  FirmwareFeaturesMask          Integer
  LocationInChassis             String
  Manufacturer                  String
  Memory
    SlotCount                   Integer
    Channels                    Integer
    Modules
      Frequency                 Integer
      Part                      String
      Serial                    String
      Size                      Integer
      Slot                      String / Integer
      Type                      String
      Vendor                    String
  PlatformFeature               Integer
  ProductName                   String
  SerialNumber                  String
  Slots
    Device                      String
    ID                          Integer
    Name                        String
    Type                        Integer
  SmUUID                        String
  Trust                         Boolean
  Version                       String

SystemParameters
  BacklightLevel                Integer
  CustomUUID                    String
  InjectKexts                   Boolean
  InjectSystemID                Boolean
  NoCaches                      Boolean
  MacAddress                    String
```
