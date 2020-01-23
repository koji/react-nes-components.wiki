# Icon
Icon has a couple of components. NesIcon, 

## NesIcon 
This component has 2 properties, iconType and iconSize.  
`iconType`	"close" | "trophy" | "coin"    
`iconSize`	"large" | "medium" | "small"    
```js
import { NesIcon } from 'nes-components';

<NesIcon iconType={"trophy"} iconSize={"medium"} />
```

## NesArt
This component has 2 properties, iconType and isAnimated. `isAnimated` is for `nes-octocat`.   
`iconType`	"nes-logo" | "nes-jp-logo" | "snes-logo" | "snes-jp-logo" | "nes-octocat" | "nes-smartphone" | "nes-phone"     
`isAnimated` boolean  
```js
import { NesArt } from 'nes-components';
<NesArt iconType={"nes-logo"} />
<NesArt iconType={"nes-octocat"} isAnimated={true} />
```

![NesArt_logo](https://github.com/koji/nes-components/blob/develop/screenshot_for_wiki/NesArt_logo.png)

## NesReactionIcon

## NesSNSIcon
This component has 2 properties, iconType and iconSize.   
`iconType`	"medium" | "twitter" | "facebook" | "instagram" | "github" | "google" | "gmail" | "linkedin" | "twitch" | "youtube" | "reddit" | "whatsapp"     
`iconSize`	"large" | "medium" | "small"    
```js
import { NesSNSIcon } from 'nes-components';
<NesSNSIcon iconType={'github'} iconSize={'medium'} />
<NesSNSIcon iconType={'youtube'} iconSize={'medium'} />
```  

![NesSNSIcon_Github](https://github.com/koji/nes-components/blob/develop/screenshot_for_wiki/NesSNSIcon_github.png)
![NesSNSIcon_Youtube](https://github.com/koji/nes-components/blob/develop/screenshot_for_wiki/NesSNSIcon_youtube.png)