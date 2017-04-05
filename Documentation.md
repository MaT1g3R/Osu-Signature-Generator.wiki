Usage instructions:   

Necessary parameters:  

    name: the name of the osu player  
    type: str  

    colour: the colour of the signature, in hex  
    type: str  

Optional parameters:  

    mode: the game mode for the signature, default is osu  
    type: osu_sig.Mode  
    pp_dis: Performance Points Display options, default is None  
    type: int  
    None: don't show,  
    0: replace level,  
    1: after accuracy,  
    2: above rank  
    

Advanced options:
    
    removemargin: Remove extra margin from avatar if True.
    type: bool
    
    flagshadow: Add a shadow behind the flag if True.
    type: bool
    
    flagstroke:  Add a white outline to the flag if True.
    type: bool
    
    opaqueavatar: Add a background behind the avatar if True.
    type: bool
    
    darktriangles: Darken the triangles on the header if True.
    type: bool
    
    darkheader: Use dark text on the header if True.
    type: bool
    
    avatarrounding: Set a custom rounding for the avatar.
    The larger the number is the more of the avatar is rounded away.
    type: int
    
    rankedscore: Show your ranked score (replaces playcount) if True.
    type: bool
    
    xpbar: Show an XP bar at the bottom if True.
    type: bool
    
    xpbarhex: Use signature colour for XP bar if True.
    To use this parameter, you must also set xpbar to True.
    type: bool
    
    onlineindicator: Show an online indicator (slows down signature)
    type: int
    1: Glow around the signature
    2: Green triangle in avatar
    3: Glow and triangle
    