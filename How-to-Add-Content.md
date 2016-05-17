You can add a new community resource or a new page. Please refer to the documentation below when adding new content.

###How to work with Markdown

All pages are written in Markdown. [See the raw files in the repo for reference on what they should look like](https://raw.githubusercontent.com/the-engine-room/level-up/gh-pages/_pages/before-an-event/creating-safe-spaces/creating-safe-spaces.md?token=ABE6fv_qOZvYliU7CUDHf31IEMsG0Bw1ks5XRCL7wA%3D%3D).

Below is an example of metadata for a markdown file on Github:

![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/metadata.png?token=ABE6fmz02Xec-ZFeSOQW564IcLmSC0cuks5XPJBVwA%3D%3D)

#### Metadata for Markdown

When adding a new page or post make sure that it has the correct front matter or metadata. Below are examples and templates.

[Example Before an Event metadata](https://the-engine-room.github.io/level-up/before-an-event/creating-safe-spaces/):

This is the only markdown file for a Before an Event page. The same metadata structure applies to You, the Trainer and After and Event.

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

##### You, the Trainer/Before an Event/After an Event Metadata Template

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

##### Curriculum Metadata Template

```
---
layout: module
title: 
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
breadcrumb: 
---

```

###Adding a new community resource

The following tutorial explains how you can contribute to the [community resources section](https://the-engine-room.github.io/level-up/community/community-resources-and-tools/) of the Level Up website.

####1. Forking the repo and submitting a pull request
#####Go to the repo's home page and click the button "Fork"
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/fork.png?token=ABE6fmK75DGm_czwbE7GFZJmgsWoz_jvks5XPHSuwA%3D%3D)
#####Navigate to the _posts folder and then resources on your forked repo
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/posts-fork.png?token=ABE6fpRAkYJSLc0L2uQOGHBib7y87A6kks5XPIUMwA%3D%3D)
#####Either make a new file or upload a file from your computer
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/new-file-fork.png?token=ABE6fgxRJDQCU-sZeJgjonUxn9PyI9s5ks5XPIU1wA%3D%3D)
#####When you are done adding new content, navigate to the original repo's home page
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/home-repo.png?token=ABE6fpWELIRd6A2t0Z2g2tnxLpgqQsTHks5XPGyJwA%3D%3D)
#####Click on the navigation element "Pull requests" and click the link "compare across forks"
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/compare.png?token=ABE6frRgCqCTeCKHRbSZzIh95HMtiFdxks5XPHUrwA%3D%3D)
#####Choose the base fork as the the-engine-room/level-up base: gh-pages and the head fork as your-github-name/level-up compare: gh-pages
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/compare-across-forks.png?token=ABE6fgyBY4add8WY0jOdOjQ-4LnmrUgBks5XPHVJwA%3D%3D)
#####Click on the button "Create pull request" and wait for the administrator of the repo to accept your pull request


####2. Getting push access to the repository and adding content directly

#####Go to the repo's home page
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/home-repo.png?token=ABE6fpWELIRd6A2t0Z2g2tnxLpgqQsTHks5XPGyJwA%3D%3D)
#####Navigate to the _posts folder and then resources
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/posts.png?token=ABE6fjk_usRK98N8UO8ND2iFe05iCQ1jks5XPG4swA%3D%3D)
#####Either make a new file or upload a file from your computer
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/new-file.png?token=ABE6frJzfzKzOtumVvfnh3NIp8M1TNoJks5XPG4-wA%3D%3D)
![](https://raw.githubusercontent.com/the-engine-room/level-up/documentation/Contribute%20Images/upload-files.png?token=ABE6fn02SiyHD4WdyhYXVVGJQGxB2LeIks5XPG5_wA%3D%3D)

###Adding a new page
If you want to add a new page, please [contact the site administrator] to talk about the options. It might make more sense to add it to the Community Resources page rather than the main navigation. The current content in *You, the Trainer*, *Before an Event*, *Curriculum* and *After an Event* was thoughtfully organized and new addition to this content must fit in with the current information architecture.