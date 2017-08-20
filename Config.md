```
ACPI
  Disabled                      Array String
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
      FIX_HDMI                  Boolean
      FIX_MCHC                  Boolean
      FIX_PNLF                  Boolean
      FIX_WIFI                  Boolean
      FIX_DISPLAY               Boolean
      FIX_IMEI                  Boolean
      FIX_INTELGFX              Boolean
      FIX_LAN                   Boolean
      FIX_HDA                   Boolean
      FIX_HEADER                Boolean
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
    GenerateCPUStates           Boolean / Dict
      CStates                   Boolean
      PStates                   Boolean
    MaxMultiplier               Integer
    MinMultiplier               Integer
    PluginType                  Integer
    SmartUPS                    Boolean

Boot
  Arguments                     String
  DefaultLoader                 String
  DefaultVolume                 String
  Fast                          Boolean
  NoEarlyProgress               Boolean
  Timeout                       Integer
  XMPDetection                  Boolean / String / Integer

CPU
  BusSpeedkHz                   Integer
  FrequencyMHz                  Integer
  Latency                       Integer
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
  BacklightLevel                Integer
  DeviceProperties              Dict
    Disabled                    Boolean
    Properties                  String
  FakeID                        Dict
    ATI                         String
    IntelGFX                    String
    LAN                         String
    NVidia                      String
    WIFI                        String
  HDALayoutId                   Integer / String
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
  DualLink                      Integer
  FBName                        String
  LoadVBios                     Boolean
  NVCAP                         String
  NvidiaSingle                  Boolean
  NvidiaNoEFI                   Boolean
  ig-platform-id                HexString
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
  BooterToPatch                 Array
    Comment                     String
    Disabled                    Boolean
    Find                        Data / HexString
    MatchOS                     String, Commas
    Replace                     Data / HexString
    Wildcard                    Integer / HexString
  Debug                         Boolean
  FakeCPUID                     Integer / HexString
  ForceKextsToLoad              String Array
  KernelPm                      Boolean
  KernelPatchesWholePrelinked   Boolean
  KernelToPatch                 Array
    Comment                     String
    Disabled                    Boolean
    Find                        Data / HexString
    MatchBuild                  String, Commas
    MatchOS                     String, Commas
    Replace                     Data / HexString
    Wildcard                    Integer / HexString
  KextsToPatch                  Array
    Comment                     String
    Disabled                    Boolean
    Find                        Data / HexString
    IsPlistPatch                Boolean
    MatchBuild                  String, Commas
    MatchOS                     String, Commas
    Name                        String
    Replace                     Data / HexString
    Wildcard                    Integer / HexString
  IOPersonalitiesInjector       Array
    Comment                     String
    Disabled                    Boolean
    IOKitPersonalities          Dict
    MatchBuild                  String, Commas
    MatchOS                     String, Commas
    Name                        String
    OSBundleRequired            String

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
  PlatformUUID                  String
  ProductName                   String
  SerialNumber                  String
  Slots
    Device                      String
    ID                          Integer
    Name                        String
    Type                        Integer
  SystemID                      String
  Trust                         Boolean
  Version                       String

SystemParameters
  BlockKextCaches               String / Array
  DisableDrivers                String / Array
  InjectKexts                   Boolean
  MacAddress                    String
  NoCaches                      Boolean
```
