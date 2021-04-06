Several custom datarefs are created in by StableApproach for requirements (and other plugins) to use.  

These include:   

 `clamb/stableapproach/position/altitude_agl_ft`  Altitude above ground (AGL) in ft  
 `clamb/stableapproach/position/altitude_msl_ft`  Altitude above main sea level (MSL) in ft  

 `clamb/stableapproach/position/groundspeed_kn`  Groundspeed in knots  
 `clamb/stableapproach/position/true_airspeed_kn`  True airspeed (TAS) in knots  
 `clamb/stableapproach/position/true_track` True track  
 `clamb/stableapproach/wx/wind_speed_kn`  Wind speed in knots


`clamb/stableapproach/position/fpa_agl_deg`  Flight path angle relative to terrain (only calculated when moving)  
`clamb/stableapproach/position/fpa_msl_deg`  Flight path angle relative to horizon (only calculated when moving)  

`clamb/stableapproach/position/vertical_speed_agl_fpm`  Vertical speed (fpm) relative to terrain  
`clamb/stableapproach/position/vertical_speed_msl_fpm`  Vertical speed (fpm) relative to MSL (basically the same as the variometer, but reacts faster)

`clamb/stableapproach/postion/pitch_ground`  Pitch attitude in degree relative to terrain/runway slope. (only calculated when moving)    
`clamb/stableapproach/terrain/slope`  Calculated terrain slope just below the aircraft. (only calculated when moving)   