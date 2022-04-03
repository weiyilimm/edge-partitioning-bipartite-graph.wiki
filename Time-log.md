# Timelog

* Algorithm for edge partitioning in bipartite graphs
* Wei Yi Lim
* 2474554L
* Sofiat Olaosebikan
* 405.5 hours

## Week 1
### 20 Sep 2021
* *3 hours* Read the projects 
* *1 hour* Choose and rank top 8 projects

## Week 2
### 1 Oct 2021
* *0.5 hours* Meet Supervisor 
* *4 hours* Read Thesis Paper
* *0.5 hours* Watch youtube about bipartite graph
### 2 Oct 2021
* *1 hour* Revise Thesis Paper

## Week 3
### 7 Oct 2021
* *0.5 hours* Meet Supervisor 
* *2 hours* Understand Perfect Matching algorithm
### 8 Oct 2021
* *3 hours* Implement Perfect Matching algorithm in python

## Week 4
### 14 Oct 2021
* *0.5 hours* Meet Supervisor 
* *3 hours* Understand Imperfect Matching algorithm

### 15 Oct 2021
* *2 hours* Read Costa Research Paper 
* *0.5 hours* Research Strongly Connected Components on google and try to understand
* *3 hours* Implement Imperfect Matching algorithm

### 16 Oct 2021
* *3.5 hours* Continue implement Imperfect Matching algorithm

## Week 5
### 21 Oct 2021
* *0.5 hours* Meet Supervisor
* *2.5 hours* Merge both perfect and imperfect matching algorithms
### 23 Oct 2021
* *1.5 hours* Fix bugs for imperfect matching

## Week 6
### 28 Oct 2021
* *0.5 hours* Meet Supervisor 
* *2 hours* Create bipartite graph generator 
### 30 Oct 2021
* *2.5 hours* Create bipartite graph generator
### 31 Oct 2021
* *4 hours* Create random bipartite graph generator

## Week 7
### 4 Nov 2021
* *0.5 hours* Meet Supervisor 
### 5 Nov 2021
* *2 hours* implement testing between Professor Sofiat's script and mine
### 6 Nov 2021
* *2.5 hours* Fix bug in Professor Sofiat's script (Hocropcraft algorithm should be called before adding y_to_x into the graph dictionary)
* *1.5 hours* Fix bug in mine's script (while loop have to break if either one of the label method return false instead of both return false)

## Week 8
### 11 Nov 2021
* *0.5 hours* Meet Supervisor 
### 12 Nov 2021
* *3 hours* Create persona and scenarios 
* *1.5 hours* Create MVP using MoSCoW

## Week 9
### 18 Nov 2021
* *0.5 hours* Meet Supervisor 
* *2.5 hours* Create prototype on Figma
### 19 Nov 2021
* *2 hours* Fix bugs on the script (y_to_x graphs are implemented wrongly)
* *1 hour* Compare the execution time between two scripts 
### 23 Nov 2021
* *0.5 hours* Try to push to github
* *0.5 hours* Write back timelog because accidentally ran `git clean -df` and every files are gone 
* *1.5 hour* Write back persona and scenario because accidentally ran `git clean -df` and every files are gone 
* *0.5 hour* Write back MoSCoW
* *5 hours* Write back algorithm because accidentally ran `git clean -df` and every files are gone 

## Week 10
### 25 Nov 2021
* *0.5 hours* Meet Supervisor 
* *0.5 hours* Change prototype on Figma
### 1 Dec 2021
* *1.5 hours* Write comments for readability
## Week 11
### 2 Dec 2021
* *0.5 hours* Meet Supervisor 
* *2.5 hours* Look into other algorithm visualisation projects

## Week 12
### 9 Dec 2021
* *0.5 hours* Meet Supervisor 


## Week 13
### 16 Dec 2021
* *1.5 hours* Write status report
* *1 hour* Research react App and create using Node.js

## Week 14
### 10 Jan 2022
* *0.5 hours* Meet Supervisor 
* *3 hours* Google about React and Watch 4 youtube videos 
* *1 hour* Create simple home page

## Week 15
### 17 Jan 2022
* *0.5 hours* Meet Supervisor 
### 18 Jan 2022
* *1 hour* Research on how to create a server in Javascript, and found `Express.js`
* *1 hour* Compare Flask vs Django vs Express.js
* *3 hours* Read several tutorial articles about Express.js and create a working server that can run python script and send the output to the FrontEnd

### 17 Jan 2022
* *0.5 hours* Convert the output of the algorithm.py from set to JSON 
* *0.5 hours* Google about why is the server not working, and find out that it is because of the path of Python
* *1 hour* Create fetch function to take in the response and parse into JSON using a for loop

## Week 16
### 24 Jan 2022
* *0.5 hours* Meet Supervisor 
* *0.5 hours* Restructure react and node.js folder 
* *0.5 hours* Create an application on Heroku
* *1 hour* Research on how to deploy onto Heroku
* *2 hours* Fix dependencies issue by using a procfile and requirements.txt (install gunicorn)
* *0.5 hours* Add Heroku post-build onto the package.json script tag (wasn't familiar with how React works and found out run build was needed for deployment)
* *0.5 hours* Create yml file for continuous deployment
* *1.5 hours* Change yml command multiple times to fix workflow 
### 26 Jan 2022
* *0.5 hours* Research on how to send user input (A JSON string) to the server 
* *1 hour* Implement Axios to take in user input from FrontEnd to Server
* *0.5 hours* Implement parameter in the Express.js server and parse it to the arguments in algorithm.py
* *1 hour* Find different solutions to get back the data from server to front end, but because Fetch does not work
* *1 hour* Implement a response consisting of the output of the Python when a post request is sent from frontend to backend
* *1 hour* Convert user input (JSON string) into the dictionary in Python (spent a lot of time to find the solution)

## Week 17
### 31 Jan 2022
* *0.5 hours* Meet Supervisor 
### 2 Feb 2022
* *1 hour* Research about other similar websites such as the previous year's project, VisualAlgo and Hopcroft-Karp visualisation online
* *3.5 hours* Recreate Figma prototype (because objective changed)
### 3 Feb 2022
* *0.5 hours* Fix SCC bug in algorithm.py
* *3 hours* Implement main page (navbar, png graph picture, buttons)
* *1 hour* Download bootstrap and research about how it works (especially grid)
* *2 hours* Google more about CSS (margin, padding, positions, grid)
* *1 hour* Create react-router to navigate through a different page

## Week 18
### 7 Feb 2022
* *0.5 hours* Meet Supervisor 
* *1 hour* Research how to create a bipartite graph on Javascript
* *2 hours* Create learn.js page (including dropdowns, onclick functions, change text-fonts)
* *1.5 hours* Populate the value of edges in the dropdown based on the constraint of
   number of vertices
* *2 hours* Change the user input into JSON and modify the post request to post the JSON to the server
* *0.5 hours* Implement code to take in three arguments (number of left, right vertices, edges) into the algorithm.py
* *1 hour* Learn and create how to show and hide the component 
* *1 hour* Learn react state and set state
### 8 Feb 2022
* *2 hours* Research how to create a bipartite graph on Javascript
* *1 hour* Fix page not responsive in mobile
* *1 hour* Learn how to pass parameters to the function in React
* *0.5 hours* Adjust the learn page div padding and margin to make it looks nicer 
### 9 Feb 2022
* *3 hours* Design and create an introduction about the algorithm and examples
* *1 hour* Research how to create a bipartite graph on Javascript
* *2 hours* Learn d3.js 
### 10 Feb 2022
* *1.5 hours* Implement function to convert JSON into the dataset (nodes and edges)
* *3 hours* Create nodes with the designs (colours, sizes, stroke)
* *0.5 hours* Experimenting with the spacing between nodes 
### 11 Feb 2022
* *1 hour* Learn the filter function in d3.js
* *3 hours* Create edges with designs (colours, sizes, stroke)
* *1 hour* Create text in the node with designs (positions, colours, font sizes)
* *0.5 hours* Fix learn button navigate to the wrong link because of the path

## Week 19
### 15 Feb 2022
* *2.5 hours* Create legends for partitioned edges in the bipartite graph 
* *3 hours* Create hover effect on the legend to highlight the edge of the partitioned set
* *1.5 hours* Design and insert the explanation onto the learn page
### 16 Feb 2022
* *0.5 hours* Think how to navigate between steps
* *1 hour* Find how to pass data between components in Javascript
* *2 hours* Create local storage to store data in one component and get the data from the other
* *3 hours* Fix that component always get the old data from local storage (by navigating new page)
### 17 Feb 2022
* *1.5 hours* Create a new learn page because of the local storage issue
* *1 hour* Create count steps when button click for moving to prev and next steps
* *0.5 hours* Create button disabled feature
* *1.5 hours* Modify the algorithm.py - change the matching variable to set and pass into the single output
* *0.5 hours* Modify the learn.js - store matching in local storage when a request is posted
* *1 hour* Fix button opacity bug that does not work after deployment (opacity 0.7 instead of 70% it is a react bug)
* *3.5 hours* Create a `matching` parameter in graph.js and loop through it to get the source and target nodes, and create highlight the matching edge in the graph by checking conditions
### 18 Feb 2022
* *0.5 hours* Insert step 2 text (and set step count) of perfect matching
* *0.5 hours* Insert step 3 text (and set step count) of perfect matching
* *0.5 hours* Insert step 4 text (and set step count) of perfect matching
* *4 hours* Create directed graph in graph.js (create arrow using SVG element with angles, colours, sizes)
### 19 Feb 2022
* *0.5 hours* Insert step 5 text (and set step count) of perfect matching
* *0.5 hours* Modify python script to take the SCC components vertices 
* *0.5 hours* Modify learn page to store SCC components to local storage
* *3 hours* Create SCC graph in graph.js 
* *0.5 hours* Insert step 6 text (and set step count) of perfect matching
### 20 Feb 2022
* *1 hour* Insert step 7,8,9 text (and set step count) of perfect matching
* *1.5 hours* Create EW, E0, E1 graphs in graph.js
* *1.5 hours* Experiment arrow left and right to trigger the button or function (doesn't work)

## Week 20
### 21 Feb 2022
* *0.5 hours* Meet Supervisor 
* *0.5 hours* Modify algorithm.py to take three sets of labelled vertices 
* *2 hours* Create label text on top of the node
### 22 Feb 2022
* *3.5 hours* = Design and create pseudocode for labelling vertices 
* *1 hour* = Create footer 
### 23 Feb 2022
* *2 hours* Insert `<a>` tag in word to let people navigate to the research paper (spent quite some time to find how to parse HTML tag in a string and ended up can change the string into `<div>` tag)
* *1 hour* Move the legend position slightly above 
### 24 Feb 2022
* *1.5 hours* = Create icon for title and nav bar
* *1 hour* = Fix button and graph height position (including research about sticky, multiple trial and error to test the best position)
* *4.5 hours* = Create legend for DM sets 
* *0.5 hours* = Insert step 5 text (and set step count) of Imperfect matching
* *0.5 hours* = Create rectangle box to show hover effect
### 25 Feb 2022
* *1 hour* = Insert step 6, 7, 8 text (and set step count) of Imperfect matching
* *3 hours* = Create graph for EW, E1 and Eprime (include algorithm.py modification)
### 26 Feb 2022
* *1 hour* = Create two flows of Imperfect matching (Step 9 and 10)
* *2 hours* = Fix bug - the dropdown doesn't change to default after the back button is pressed 
* *0.5 hours* = Fix react set mutated stage warning - assign value using setState instead of this.state
* *0.5 hours* = Insert details in the learn page and add `<a>` tag in final step to indicate user go learn perfect algo
* *0.5 hours* = Fix the height of the graph in step 9
* *2.5 hours* = Fix variable reassign bug - use union instead of update because the update is a pointer pointing to the first variable 
* *3.5 hours* = Implement step 10 to 15 in Imperfect matching

### 27 Feb 2022
* *2 hours* Create highlight box for exposed vertices
* *1 hour* Insert title and description meta tags and try looking into SEO from a few articles on google
* *0.5 hours* Create a new 192x192 logo into the index.html 

## Week 21
### 28 Feb 2022
* *0.5 hours* Meet Supervisor 
* *1 hour* Change the DM sets colour according to the legend (suggested by Professor Sofiat)
### 1 Mar 2022
* *0.5 hours* Upload MoSCoW into GitHub wiki
* *1 hour* Minify React Code
* *1.5 hour* Fix Heroku pipeline failed due to ahead of commits
* *1 hour* Look into the ethics checklist 
* *1 hour* Research on how to create a questionnaire
### 2 Mar 2022
* *1 hour* Research about qualitative vs quantitative data for survey 
* *2 hours* Write introduction survey script
* *7 hours* Design survey
### 3 Mar 2022
* *0.5 hours* Double check the survey
* *2 hours* Clean some grammatical errors from the website and highlight some words
### 4 Mar 2022
* *1 hour* Fix SCC bug from graph.js
* *4 hours* Rewrite the sentences in steps of perfect matching
* *1 hour* Refactor code of algo.js
### 5 Mar 2022
* *5 hours* Refactor code of algo.js
* *2 hours* Rewrite explanation of steps to make it more comprehensive for end-user
### 6 Mar 2022
* *0.5 hours* Refactor code of graph.js
* *2 hours* Rewrite explanation of steps to make it more comprehensive for end-user
* *2 hours* Fix SCC bug - it only shows one SCC in the graph when there are two SCCs
* *1 hour* Testing the algorithm.py output
* *1 hour* Fix grammar and spelling errors

## Week 22
### 7 Mar 2022
* *0.5 hours* Meet Supervisor 
* *3.5 hours* Create a pop up for cartesian product (research explanation, bootrap modal, design in figma)
* *0.5 hours* Fix pop up unscrollable
* *1.5 hours* Create pop up for SCC (include design graph in figma)
### 8 Mar 2022
* *2 hours* Finding friends to spread the survey 
* *6 hours* Research and write on the motivation of bipartite graph, maximum cardinality matching and edge partitioning (include learning reference in bib of Harvard style)

### 9 Mar 2022
* *1 hour* Finding friends to spread the survey 
* *3 hours* Research and write on the motivation of bipartite graph, maximum cardinality matching and edge partitioning (include learning reference in bib of Harvard style)
* *2.5 hours* Watch David Manlove's lecture at St Andrews on youtube
* *0.5 hours* Create new repo and push to github
* *2 hours* Write pseudocode

### 10 Mar 2022
* *7 hours* Research and write backgrounds
### 11 Mar 2022
* *4 hours* Write outlines and limitations
### 12 Mar 2022
* *7 hours* Restructure introduction and background, finish relevant work

## Week 23
### 14 Mar 2022
* *0.5 hours* Meet Supervisor 
### 16 Mar 2022
* *10 hours* Research about cognitive load theory and instructional design, how to write similar applications (e.g. should I include evaluation in here, should I talk about the pros and cons about the system, can related work involve like a personal opinion, how to review a product, how to find the limitations, how to link it back to the objectives, how to review without bias)
### 17 Mar 2022
* *2 hours* Restructure aims and objectives (because I include MVP features in here which is wrong)
* *7 hours* Write relevant products
### 18 Mar 2022
* *2 hours* Restructure aims and objectives (because I include MVP features in here which is wrong)
* *9 hours* Finish background, reread everything and correct grammar, write analysis
### 19 Mar 2022
* *5 hours* Write analysis, create user persona

## Week 24
### 22 Mar 2022
* *7 hours* Write user scenarios, and MoSCoW
### 25 Mar 2022
* *5 hours* Write MoSCoW
### 26 Mar 2022
* *4 hours* Write MoSCoW
### 27 Mar 2022
* *8 hours* Write design and create flowchart diagram

## Week 25
### 28 Mar 2022
* *7 hours* Finish algorithm design and create system diagram
### 29 Mar 2022
* *4 hours* Write system design
### 30 Mar 2022
* *12 hours* Finish system design
### 31 Mar 2022
* *10 hours* Write Implementation
### 1 April 2022
* *10 hours* Write Implementation
### 2 April 2022
* *7 hours* Finish algorithm in implementation