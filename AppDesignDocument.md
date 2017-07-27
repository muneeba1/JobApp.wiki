## Table of Contents

### App Design

#### Objective
[explain the goal of the app]

To create an job board app for high school and college students. They can view and apply for part time jobs, internships, and summer programs.

#### Audience
High school and college students.



#### Experience
1. Apply to jobs



[Back to top ^](#)

---

### Technical

#### Screens
* PT Jobs
* Internships
* Summer Programs



#### External services
* Indeed API



#### Views, View Controllers, and other Classes
* Views
  * PostsTableViewCell

* View Controllers
  * PTJobsViewController
  * InternshipsViewController
  * SummerViewController


All my screens
* Other Classes
  * [list any other classes you will need]

#### Data models
* JobPost

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* Planning my app.

#### Week 2
_finishing a usable build_

* Monday:
    * ~~Create Prototype/Wireframe (all day)~~

* Tuesday:
    * ~~Set up deliverables: View Controllers, Labels, Buttons (1 hour)~~
    * ~~Look at the Indeed App, figure out how to make your app different from others (1/2 hour)~~
    * ~~Start integrating Indeed API (3 hours).~~

* Wednesday:
    * ~~Working on API~~
        * ~~Create initializer for XML (2 hours)~~
        *~~ Formulate Alamofire requests (2 hours)~~

* Thursday:
     * ~~Present data in tableview (1 hour)~~
     * ~~Filter data for PT Jobs (5 mins)~~
     * ~~Figure out search bar stuff (took rest of the day)~~
     
* Friday:
    * ~~Setup search bar (1 hour)~~
    * ~~Setup Detailed View page~~

#### Week 3
* Monday:
    *~~Setup detailed view page (all day)~~
        * ~~Create detailedViewController~~
        * ~~Create segue between cell and detailedViewController~~
        * ~~Get data from PTJobsViewController using prepare for segue func~~
        * ~~Setup all labels/variables~~

* Tuesday:
    *~~Setup Apply button to open url in web view (1 hour)~~
    *~~Finish setting up search bar~~
        * ~~setup keyword search bar (1 hour)~~
        * ~~modify url to load data using search bar data(1 hour)~~

* Wednesday:
    * ~~setup pagination~~

* Thursday:
    *~~Start on UI (2 hours)~~

* Friday:
    *~~Figure out how to make the url not be space sensitive (1/2 hour-1 hour)~~
    *~~Add attributes for Indeed and Icons8.~~
    *~~Setup location search bar (1 hour)~~

#### Week 4

* Monday:


* Tuesday:
//absent

* Wednesday:

    *~~Get location search bar to show results (1 hour)~~
    *~~ Integrate location search bar with scrollView(1 hour)~~

* Thursday:
   * Add search/cancel buttons to search bar (1/2 hour)
   * Add functionality to search/cancel buttons. Search will show results, cancel will reload original data (1/2      hour)
   * Format location search bar to only show when user clicks only keyword search bar(2 hours)

* Friday:

    * Polish/Test all pages throughly (1 hour)
    * Ship app?(1 hour)
    * Add a favorite button to all posts/pages (5 mins)
        * Prototype favorites/saved page (1/2 hour)
    * Work on page (2 hours)
        * add to storyboard
        * create controller 
        * setup controller
        * add delete button 
        * append all favorited posts to page
        * add favorited button animation


#### Week 5
_starting the polish_

Monday:
 * Work on add a post job page (4 hours)
        * Create a prototype of page (1/2 hour)
        * Add to storyboard
        * Create controller
        * Setup controller (Labels and text fields for job post components: jobName, compName, location, 
description, pay)
        * Add save/cancel/post buttons
        * Append post to jobs array when user clicks on post button
    * Test throughly (1/2 hour)
    * Research Glassdoor API for reviews page (1/2 hour)

Tuesday:
 * Work on Reviews page (4.5 hours)
        * Create a prototype of page (1/2 hour)
        * Add to storyboard
        * Create controller
        * Setup controller
        * Integrate Api
        * Add a add review button 

Wednesday:
    * Work on Review Button page (2 hours)
        * Prototype add review page ( 1/2 hour)
        * create storyboard
        * create controller
        * setup controller
        * add save/cancel/post buttons
        * append review post to reviews page
    * Add UI to all new pages (1 hour)
    * Test/Polish all pages (1 hour)


#### Week 6
_submitting to the App Store_

* Any last minute changes.

[Back to top ^](#)