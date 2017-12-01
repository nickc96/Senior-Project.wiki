# Week 11 (Week of 11/27):

This week, I worked on fixing up the algorithm for the sprint 3 review by making sure it worked with a list of inputs and making sure it worked for outputting more than the top 1. In addition, I worked on allowing the user to rate anime on their list as they search. I also worked on the logo for the final presentation. Finally, John and I met to work on the poster for a bit.

Next week, the plan is to have an AMAZING presentation.

There were no real blockers this week.

# Week 10 (Week of 11/13):

This week, I worked on making sure the algorithm allows multiple shows as inputs and also outputs the top few shows. As of right now, however, I'm still trying to work on getting the top few shows to output and I'm getting some errors there. I also went back to fix up some previous code that I wrote.

The next steps are to finish up work on the algorithm and to fix all the bugs that are currently in the code. John is also working on the GUI and finishing the database right now, so we hope to have those finished soon as well.

I didn't have any real blockers this week, but a lot of time was spent on fixing bugs that were created when I tried to add other features. 

# Week 9 (Week of 11/6):

I met with Professor Mitchell on Monday. One thing that I realized was that if I had time, it would be better to work on a bunch of algorithms before perfecting one, but since I'm low on time, I've decided to work on the k-nearest neighbors algorithm since it works and I'll try to perfect that one by weighing each attribute. This week, I also worked in the new attributes rating and type so that it works with the database that John has been working on. Finally, I set up a file that reads in the user input.

The next step for next week is to start working on aggregating the list's information for each attribute so that I can compare those to the rest of the database.

I didn't have too many blockers this week.

# Week 8 (Week of 10/30):

As I mentioned last week, I wasn't able to do any work for the project besides preparing for the sprint 2 review. I have a case competition going on for one of my classes that will take up all my time for the few days that I have to work on it.

Next week, I will continue working on the k-means algorithm which I started in week 7. I discussed with John and he mentioned that he will probably be able to finish the database information retrieval by the end of this week. I will also probably have to make a sample list of anime that someone could potentially watch to use as training data for future algorithm testing. In addition, I made plans to meet with Professor Mitchell again on Monday to ask about some questions that I have.

My main blocker this week is the case competition and the fact that I needed some time to discuss and prepare for the sprint 2 review.

# Week 7 (Week of 10/23):

This week, I started working on the K-means algorithm. I was not able to finish, but I made some related methods for summarizing all the genres and studios in the database and I fixed some of the methods like the union and intersection methods.

Next week, I will not be able to do much because I have a case competition for one of my classes that takes all of Wednesday through Saturday. The only things that I might be able to do is prep for sprint 2.

The only real blocker that I had was deciding what algorithm to work on. I was going to do Naive Bayes but the training data (a list of anime watched already) would be lacking for the database size.

# Week 6 (Week of 10/16):

This week, I was able to complete the K-nearest neighbor algorithm and got it to work. This also involved creating new methods relating to the algorithm such as a distance method.

Next week, I will try another algorithm, but I'm not sure which one yet. K-nearest neighbor was a relatively easy algorithm to make, though, so I might only be able to start the next algorithm and might not be able to finish it in a week.

My main blocker this week was that I had 2 midterms, but they weren't too time consuming so it wasn't too bad.

# Week 5 (Week of 10/2):

This week, I was very busy with midterms and interviews, so I couldn't do any work on the project.

Next week, I plan to start working on an algorithm. Since it is break, however, I might only get to start on the algorithm and I don't know if I'll actually be able to finish it.

My main blocker this week was work outside of the senior project that took priority. This will be cleared up next week and most of the weeks after that.

# Week 4 (Week of 9/25):

This week was our presentation for Sprint 1, so we didn't do as much work since we were preparing for that. We mainly decided to update our anime list with more variables and more shows so that we can test algorithms better in the future.

For next week, I will work on the algorithms, hopefully trying out K-nearest neighbor. After some discussion, John mentioned that he could try web crawling to try and access an anime database. This is a pretty big change of direction for our project, but we figured it would make sense because currently I am in a class that teaches machine learning algorithms and John is in a class for information retrieval, so splitting up the work this way would help focus on our strengths.

My main blocker this week was a lack of time. Midterms are coming up and I've had a lot of busy nights, but hopefully this will get better and I can catch up more after break.

# Week 3 (Week of 9/18):

After realizing that we needed a method to compare anime Genres since Genres are stored as lists for each anime, I decided to write this method. My strategy was to calculate the intersection of the two lists divided by the union of the two lists. I talked with John and we decided that I do this method and John focuses on randomly inputting the anime. Partitioning will then be as simple as splitting up the anime list to use the first 60% as training and the last 40% as testing.

For next week, we have the basics covered, so we are going to try to implement the algorithm itself starting with K-nearest neighbors. We will also add another 6 anime to the database so that we have an even 10 to work with for the sake of partitioning.

There are no real blockers for me right now. I have not run into any issues with pushing and pulling files from Github. If anything, I feel like the code that I wrote is not efficient, but since it works, I think it is fine for now. If we have time later, we can clean it up.

# Week 2 (Week of 9/11):

This week, we split up our part of the code based on what we planned last week. I created the base of the code that read in a text file so that we could access the information to manipulate in the future. For our text file, we just used 4 anime with just a list of their categories. 

Next week, we plan to work on mixing up the anime inputted and figuring out how to partition the data into different groups (either training, validation, and testing or just training and testing). This will set us up to actually implement machine learning algorithms afterwards.

So far, there haven't been any major blockers for me. I think that what I did this week helped catch myself up with coding. Uploading the files onto GitHub took me a little while to do, but since I figured that out this week as well, I think that it should be less of an issue going forward.

# Week 1 (Week of 9/4):

Initially, I took some time to try and see if I can access an anime database that we could use as a base for the project. Unfortunately, I didn't find any way to access the database from the popular website called myanimelist. I will try to find a way to access a different anime database next week, but I won't take as long with this because the focus of our project is on the algorithm and not the database. If we cannot access a database, we will just hand input a limited list of anime just to show that it works on that sample size first.

On Thursday, we met with Professor Mitchell, who teaches machine learning, to discuss our project. He asked some interesting questions that helped us clarify what our goal was. The following are a few of the main points and our decisions, if applicable.
- Do we want our algorithm to be content based (use variables to connect what they watched with what they might like) or collaborative (find a person who watched similar anime and recommend shows from their list that you haven't watched yet)
     - We decided on content based because collaborative would require a lot of data from users in order to base future suggestions on. In addition, our original though was to use content because we were interested in how different aspects could be used to predict what a person likes.
- Do we want our focus to be how the algorithm communicates with the UI or on the algorithm itself. This should help determine where we start. Also, if we decide to focus on the UI first, maybe deciding to do a web based UI, we need to keep this in mind when choosing what language to write the algorithm in.
     - We decided to focus on the algorithm portion because we both agreed that was more interesting. So we decided that we would initially use a text file as input and have our program read from there so that we could focus on writing an algorithm.
- In general, he suggested to start small and work incrementally upwards. For the algorithm, he suggested that we start with a simple algorithm, like k-nearest neighbors, and then see if other algorithms improve overall performance. He also suggested to focus on writing a program that can read and store data, since that is necessary for the base of all algorithms going forwards.

Finally, we met together on Friday to talk about where we were with the project and where we wanted to go. We also wanted to decide what we wanted to do for next week. We also discussed what variables we might want to use, but decided to just stick with title and category for now and then expand to other variables as we improve the algorithm. In the future, we plan to do these Friday meetings as a kind of wrap up for the week and to plan for the next week. These meetings are also in lieu of meeting Wednesday nights during class time.

For next week, we plan to create the skeleton of our program in Java. I am going to write a program to read in data from a text file and John is going to write code to create an object that stores information like the title and category of the anime. I am also going to try implementing simple machine learning algorithms as we learn about them in class so that I get a better understanding of how they work and how they can be applied to our project.

One of our main blockers right now is that we are both a little rusty when it comes to coding in general. Because of this, we want to take the first few weeks slower and make sure that the code is good before rushing and moving on to writing advanced algorithms.