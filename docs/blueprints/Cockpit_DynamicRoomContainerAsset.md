# Cockpit_DynamicRoomContainerAsset

PathID: `-494139184082965693`  
Source: `blueprints_assets_all` bundle dump.

```json
{
  "m_GameObject": {
    "m_FileID": 0,
    "m_PathID": 0
  },
  "m_Enabled": 1,
  "m_Script": {
    "m_FileID": 1,
    "m_PathID": 597768047574383286
  },
  "m_Name": "Cockpit_DynamicRoomContainerAsset",
  "m_WeightedRoomDatas": [
    {
      "m_Value": { "m_FileID": 0, "m_PathID": -2152494857030687651 },
      "m_Weight": 1.0,
      "m_Percent": "25.00 %",
      "m_Restrictions": [ /* 4 PathIDs */ ]
    },
    {
      "m_Value": { "m_FileID": 0, "m_PathID": 7379542353209519293 },
      "m_Weight": 1.0,
      "m_Percent": "25.00 %",
      "m_Restrictions": [ /* 5 PathIDs */ ]
    },
    {
      "m_Value": { "m_FileID": 0, "m_PathID": 8198463611091831160 },
      "m_Weight": 1.0,
      "m_Percent": "25.00 %",
      "m_Restrictions": [ /* 3 PathIDs */ ]
    },
    {
      "m_Value": { "m_FileID": 0, "m_PathID": -7394367746864503545 },
      "m_Weight": 1.0,
      "m_Percent": "25.00 %",
      "m_Restrictions": [ /* 1 PathID */ ]
    }
  ],
  "m_DefaultRoomData": {
    "m_FileID": 0,
    "m_PathID": -2152494857030687651
  }
}
```

**Notes**  
Dynamic room container. Four equally weighted (25%) room data options, each with restriction lists (PathIDs to other assets).  
Default room data points at the first entry.  
Relevant for understanding how the game randomizes cockpit interiors.
