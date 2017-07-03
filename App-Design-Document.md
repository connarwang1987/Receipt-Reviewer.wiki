Welcome to the Receipt-Reviewer wiki!
## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
Record users' receipts, categorizing items and prices, giving advices to users for saving money in certain categories.

#### Audience
People who does shopping and wish to know how much they spend each month and also who wish to save money.
#### Experience
As a normal user, I want to know how much I spend each month so that I could know if I'm spending too much money.
As a power user, I want to know how I can save more money depends on my monthly spends, so that I could save more money and time to figure out better ways myself.
[Back to top ^](#)

---

### Technical

#### Screens
The receipt catalog: a table view with each cells that show each receipt you scanned/typed in to the app(with the date)
The detailed receipt: in a format just like our normal receipts with items, prices and dates.
The report screen: presents a pie chart shows you different percentage you spend in each category with the total amount of money, a chart that presents you your daily/monthly/annual spends growths and a help section that show user advices on how to save money.
#### External services
Scanning services for recognition of different items and prices on the receipts
#### Views, View Controllers, and other Classes
* Views
receiptCatalogTableView
* View Controllers
receiptViewController, reportViewController
* Other Classes
AdviceService, CategorizingService
#### Data models
* [list all Parse data models your app will need]

[Back to top ^](#)

---

### MVP Milestones
The basic prototype will allow users to enter a list of items and prices to be recorded in the app, the app will do calculations to give datas about the total amount spend in a month,  be able to give user the spending growth chart.

#### Week 1
_planing your app_
* setting up the receiptCategoryTableView,receiptViewController, allows different receipt sections to be     generated.
  setting up the camera scan ability, implementing data into receipt sections.

#### Week 2
_finishing a usable build_
* setting up the reportViewController, implementing the ability to present data charts, do basic add/subtraction calculation for money amounts. 

#### Week 3
*  implementing pie charts and the categorizing ability to the app, design advices for different cases

#### Week 4
* solve bugs, improve screen presentations, adding extra usable contents

#### Week 5
_starting the polish_
* start product testing, gather advices, improve the app with them

#### Week 6
_submitting to the App Store_
* wait for the app to be confirmed, present it on demo day
[Back to top ^](#)