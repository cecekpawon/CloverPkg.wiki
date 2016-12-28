## Config

```
Boot
  Arguments                     String
  Timeout                       Integer
  Fast                          Boolean
  NoEarlyProgress               Boolean
  DefaultVolume                 String
  DefaultLoader                 String
  Debug                         Boolean
  NeverHibernate                Boolean
  XMPDetection                  Boolean / String / Integer

SystemParameters
  InjectKexts                   Boolean
  NoCaches                      Boolean

KernelAndKextPatches
  Debug                         Boolean
  FakeCPUID                     Integer / HexString
  AsusAICPUPM                   Boolean
  KernelPm                      Boolean
  ATIConnectorsController       String
  ATIConnectorsData             Data / HexString
  ATIConnectorsPatch            Data / HexString
  ForceKextsToLoad              String Array
  KextsToPatch                  Array
    Name                        String
    Comment                     String
    Find                        Data / HexString
    Replace                     Data / HexString
    Disabled                    Boolean
    MatchOS                     String, Commas
    MatchBuild                  String, Commas
    IsPlistPatch                Boolean
  KernelToPatch                 Array
    Comment                     String
    Find                        Data / HexString
    Replace                     Data / HexString
    Disabled                    Boolean
    MatchOS                     String, Commas
    MatchBuild                  String, Commas

GUI
  TextOnly                      Boolean
  ScreenResolution              String
  Hide                          Array String
  Theme                         String
  Scan                          Boolean / Dict
    Entries                     Boolean
    Tool                        Boolean
    Linux                       Boolean
    Android                     Boolean
  Custom                        Dict
    Entries                     Array
      Disabled                  Boolean
      Volume                    String
      Path                      String
      Settings                  String
      CommonSettings            Boolean
      AddArguments              String
      Arguments                 String
      Title                     String
      FullTitle                 String
      Image                     String
      ImageData                 Data
      DriveImage                String
      DriveImageData            Data
      Hotkey                    String
      Hidden                    String / Boolean
      Type                      String
      VolumeType                String / Array
      InjectKexts               String / Boolean
      NoCaches                  Boolean
      SubEntries                Boolean / Array
    Tool                        Array
      Disabled                  Boolean
      Volume                    String
      Path                      String
      Arguments                 String
      Title                     String
      FullTitle                 String
      Image                     String
      ImageData                 Data
      Hotkey                    String
      Hidden                    String / Boolean
      VolumeType                String / Array

SMBIOS
  ProductName                   String
  BiosVendor                    String
  BiosVersion                   String
  BiosReleaseDate               String
  Manufacturer                  String
  Version                       String
  Family                        String
  SerialNumber                  String
  SmUUIDv                       String
  BoardManufacturer             String
  BoardSerialNumber             String
  Board-ID                      String
  BoardVersion                  String
  BoardType                     String
  LocationInChassis             String
  ChassisManufacturer           String
  ChassisAssetTag               String
  ChassisType                   Integer
  FirmwareFeatures              Integer
  Trust                         Boolean
  Memory
    SlotCount                   Integer
    Channels                    Integer
    Modules
      Slot                      String / Integer
      Size                      Integer
      Frequency                 Integer
      Vendor                    String
      Part                      String
      Serial                    String
      Type                      String
  PlatformFeature               Integer
  Slots
    Device                      String
    ID                          Integer
    Type                        Integer
    Name                        String

Graphics
  Inject                        Boolean / Dict
    Intel                       Boolean
    ATI                         Boolean
    NVidia                      Boolean
    VRAM                        Integer
  LoadVBios                     Boolean
  VideoPorts                    Integer
  BootDisplay                   Integer
  FBName                        String
  NVCAP                         String
  display-cfg                   String
  DualLink                      Integer
  CustomEDID                    Data
  NvidiaSingle                  Boolean
  ig-platform-id                HexString
  snb-platform-id               HexString

Devices
  SetIntelBacklight             Boolean
  Inject                        Boolean
  Properties                    String
  NoDefaultProperties           Boolean
  UseIntelHDMI                  Boolean
  Arbitrary                     Array
    Comment                     String
    PciAddr                     String
    CustomProperties            Array
      Key                       String
      Value                     String / Integer / Data
  AddProperties                 Array
    Device                      String
    Key                         String
    Value                       String / Integer / Data
  FakeID                        Dict
    ATI                         String
    NVidia                      String
    IntelGFX                    String
    LAN                         String
    WIFI                        String
  Audio
    Inject                      Integer / String

ACPI
  DropTables                    Array
    Signature                   String
    TableId                     String
    Length                      Integer
  DSDT
    Debug                       Boolean
    Name                        String
    FixMask                     Integer
    Fixes
      AddMCHC_0008              Boolean
      AddPNLF_1000000           Boolean
      AddHDMI_8000000           Boolean
      FixDisplay_0100           Boolean
      FixLAN_2000               Boolean
      FixAirport_4000           Boolean
      FixHDA_8000               Boolean
      FIX_INTELGFX_100000       Boolean
    Patches                     Array
      Comment                   String
      Disabled                  Boolean
      Find                      Data
      Replace                   Data
    ReuseFFFF Boolean
    DropOEM_DSM   Integer / Dict
      ATI                       Boolean
      NVidia                    Boolean
      IntelGFX                  Boolean
      HDA                       Boolean
      HDMI                      Boolean
      SATA                      Boolean
      LAN                       Boolean
      WIFI                      Boolean
      USB                       Boolean
      LPC                       Boolean
      SmBUS                     Boolean
      Firewire                  Boolean
      IDE                       Boolean
  SSDT
    Generate                    Boolean / Dict
      PStates                   Boolean
      CStates                   Boolean
    DropOem                     Boolean
    EnableC7                    Boolean
    EnableC6                    Boolean
    EnableC4                    Boolean
    EnableC2                    Boolean
    DoubleFirstState            Boolean
    MinMultiplier               Integer
    MaxMultiplier               Integer
    PluginType                  Integer
    DropMCFG                    Boolean
    smartUPS                    Boolean
  DisabledAML                   Array String
  SortedOrder                   Array String

CPU
  QPI                           Integer
  FrequencyMHz                  Integer
  Type                          Integer
  QEMU                          Boolean
  UseARTFrequency               Boolean
  BusSpeedkHz                   Integer
  Latency                       Integer
  TurboDisable                  Boolean

RtVariables
  ROM                           String
  MLB                           String
  CsrActiveConfig               Integer
  BooterConfig                  Integer

SystemParameters
  BacklightLevel                Integer
  CustomUUID                    String
  InjectSystemID                Boolean
```