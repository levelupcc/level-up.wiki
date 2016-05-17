All pages are written in Markdown. [See the raw files in the repo for reference on what they should look like](https://raw.githubusercontent.com/the-engine-room/level-up/gh-pages/_pages/before-an-event/creating-safe-spaces/creating-safe-spaces.md?token=ABE6fv_qOZvYliU7CUDHf31IEMsG0Bw1ks5XRCL7wA%3D%3D).

Below is an example of metadata for a markdown file on Github:

![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/metadata.png?token=ABE6fmz02Xec-ZFeSOQW564IcLmSC0cuks5XPJBVwA%3D%3D)

### Metadata for Markdown

When adding a new page or post make sure that it has the correct front matter or metadata. Below are examples and templates.

[Example Before an Event metadata](https://the-engine-room.github.io/level-up/before-an-event/creating-safe-spaces/):

This is the only markdown file for a Before an Event page. The same metadata structure applies to You, the Trainer and After an Event.

```
---
layout: content-page
title: Creating Safe Spaces
author: Sandra Ljubinkovic
summary: "Training can be an emotional experience, in particular for participants experiencing constant stress or trauma. As a trainer, creating a safe space is the basis for your work, crucial for creating a sense of physical safety as well as a sense of confidence in a group."
date: 08/00/2014
permalink: /before-an-event/creating-safe-spaces/
parent: Before an Event
breadcrumb: Creating Safe Spaces
---
```

[Example Curriculum index metadata](https://the-engine-room.github.io/level-up/curriculum/mobile-safety/):

This page aggregates all mobile safety modules.

```
---
layout: page-index
title: Mobile Safety
author: To be updated
summary: To be updated
date: 2016-05-00
permalink: /curriculum/mobile-safety/
parent: Curriculum
breadcrumb: Mobile Safety
---
```

[Example Module index metadata](https://the-engine-room.github.io/level-up/curriculum/mobile-safety/how-mobile-networks-work/):

This is an example of a mobile safety module. The metadata is different because it includes ADIDS information and metadata values like Platform and Level.

```
---
layout: module
title: How Mobile Networks Work
author:
date: 03/00/2016

activity:
  - name: "Where Am I?"
    url: /curriculum/mobile-safety/how-mobile-networks-work/activity-discussion/where-am-i/

input:
 - name: "Mobile Devices: How Do They Work?"
   url: /curriculum/mobile-safety/how-mobile-networks-work/input/how-do-mobile-devices-work/

deepening:
 - name:
   url:

synthesis:
 - name:
   url:

platforms:
level: Fundamental
prerequisites:
permalink: /curriculum/mobile-safety/how-mobile-networks-work/
parent: Mobile Safety
breadcrumb: How Mobile Networks Work
---
```

[Example of ADIDS metadata within curriculum](https://github.com/the-engine-room/level-up/blob/gh-pages/_pages/curriculum/mobile-safety/how-mobile-networks-work/activity-discussion/where-am-i/where-am-i.md):

This is an example of an activity and discussion page so it includes metadata like duration and adids type.

```
---
layout: content-page
title: "Activity & Discussion: Where Am I?"
author: Alix Dunn
summary: "This is an activity that illustrates how mobile devices communicate with mobile networks, highlighting how locations of mobile devices are triangulated as part of routine communication with these networks.This leads into a discussion that will get participants thinking critically about the implications of the geolocation and tracking capabilities of mobile devices."
permalink: /curriculum/mobile-safety/how-mobile-networks-work/activity-discussion/where-am-i/
breadcrumb: "AD: Where Am I?"
date: 2014-03-00
adids: Activity and Discussion
parent: Basics of Mobile Devices
duration: 30-45 minutes
---
```

#### You, the Trainer/Before an Event/After an Event Metadata Template

```
---
layout: content-page
title: 
author: 
summary: ""
date: MM/DD/YYYY
permalink:
parent:
breadcrumb:
---

```

#### Curriculum Metadata Template

```
---
layout: module
title: ""
author: 
date:

activity:
  - name: 
    url: 

input:
 - name: 
   url: 

deepening:
 - name:
   url:

synthesis:
 - name:
   url:

platforms:
level: 
prerequisites:
permalink: 
parent: 
breadcrumb: ""
---

```

#### ADIDS within Curriculum Metadata Template

```
---
layout: content-page
title: ""
author: 
summary: ""
permalink: 
breadcrumb: ""
date: 
adids: 
parent: 
duration: 
---
```