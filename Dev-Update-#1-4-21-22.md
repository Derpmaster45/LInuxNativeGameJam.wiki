In this update, I will document all of the issues I have had so far in the games development life cycle. Before all of that I have to go into the project specifications:
Project Development Start date 4-19-22
Project toolset C++ and VSCode
Target Platform(s) Linux 
Project goals: Create a text based adventure game in C++, while documenting the things I am struggling with.
Now that is out of the way. The first thing that I noticed was that I could not use strings in switch statements. I had an error that said it had to be a literal or enum. I solved this by having the occupation choice be linked to a number (ie banker being 2, and farmer being 3). At this point in the games life cycle there are only 2 occupation choices. 
Another issue I am having is using cin, with cin only 1 string of characters is captured and stored in a variable. Cin does not like whitespace. I have tried using getline, but that only returns:
I enter Pick it up (it refers to bottle)
What console reads:
it up

The solution, may not be the best but I am using switches that are controlled by number inputs.