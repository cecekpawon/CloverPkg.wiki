```
Theme

  Background
    Type                        String
    Path                        String
    Sharp                       Integer

  Banner                        String / Dict
    Path                        String
    ScreenEdgeX                 String
    ScreenEdgeY                 String
    DistanceFromScreenEdgeX%    Integer
    DistanceFromScreenEdgeY%    Integer
    NudgeX                      Integer
    NudgeY                      Integer

  Badges
    Swap                        Boolean
    Show                        Boolean
    Inline                      Boolean
    OffsetX                     Integer
    OffsetY                     Integer
    Scale                       Integer

  Origination
    DesignWidth                 Integer
    DesignHeight                Integer

  Layout
    BannerOffset                Integer
    ButtonOffset                Integer
    TextOffset                  Integer
    AnimAdjustForMenuX          Integer
    MainEntriesSize             Integer
    TileXSpace                  Integer
    TileYSpace                  Integer
    SelectionBigWidth           Integer
    SelectionSmallWidth         Integer
    PruneScrollRows             Integer
    IconScale                   Integer

  Components
    Banner                      Boolean
    Functions                   Boolean
    Help                        Boolean
    Reset                       Boolean
    Shutdown                    Boolean
    Exit                        Boolean

  Selection
    TextColor                   Integer
    Color                       Integer
    Small                       String
    Big                         String
    Indicator                   String
    OnTop                       Boolean
    ChangeNonSelectedGrey       Boolean

  Scroll
    Width                       Integer
    Height                      Integer
    BarHeight                   Integer
    ScrollHeight                Integer

  Font
    Type                        String
    Path                        String
    TextColor                   Integer
    CharWidth                   Integer
    CharRows                    Integer

  Anime
    ID                          Integer
    Path                        String
    Frames                      Integer
    FrameTime                   Integer
    ScreenEdgeX                 String
    ScreenEdgeY                 String
    DistanceFromScreenEdgeX%    Integer
    DistanceFromScreenEdgeY%    Integer
    NudgeX                      Integer
    NudgeY                      Integer
    Once                        Boolean
```

## Example

```xml
<key>Theme</key>
<dict>
  <key>Font</key>
  <dict>
    <key>TextColor</key>
    <string>0x8d9ec3ff</string>
  </dict>
  <key>Layout</key>
  <dict>
    <key>PruneScrollRows</key>
    <integer>5</integer>
  </dict>
  <key>Selection</key>
  <dict>
    <key>Color</key>
    <string>0x283146ff</string>
    <key>TextColor</key>
    <string>0xe2ebfcff</string>
  </dict>
</dict>
```

## Screenshot

[[assets/theme-1.png]]

## Explanations

Parent | Key | Value | Description
:--- | :--- | :--- | :---
Font | TextColor | Hex String | Static text color in 0xRRGGBBAA format
Layout | PruneScrollRows | Integer | Custom bottom spaces (RowHeight * Value)
Layout | IconScale | Integer | Scaling Volume & Tool icons
Selection | Color | Hex String | Hover background color in 0xRRGGBBAA format
Selection | TextColor | Hex String | Hover text color in 0xRRGGBBAA format
