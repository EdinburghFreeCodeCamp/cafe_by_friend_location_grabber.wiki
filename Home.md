# The problem
When you and a friend live in different neighborhoods or you want to meet people but you have no idea where they live, it can be hard to pick a suitable meetup point. At the last Free Code Camp Edinburgh, held near Haymarket, meet up 3 people came from Meadowbank and one from Duddingston. It would have been better to hold the meetup in Portabello, Willowbrae, Duddingston, or Meadowbank.

# The solution
Use this web app! Setup a 'group' to get a shareable link for your friends. We will ask them for anonymous location data. Check the website once some results are in for a list of suitable cafes.

# The nitty - gritty
| thing  | answer |
| --- | --- |
| language  | python |
| framework | django 1.8 |
| database  | ? mysql ? It should be remote as other wise we'll lose all the data when we re-deploy! |
| deployment | Zeit? Heroku? IBM BlueMix? |
| What even is "anonymous location data" | We only need to know the postcodes of members. Not names or emails. |
| How much personal data | As little as possible. |
| How long will you store this data | We should have a job that will cascade delete groups after a month. ? |
| Where will cafe data come from | A cache of an api. When we get a new request, if we already have cafes in their city, and our data is fairly recent, we will use our copy. Otherwise, we will refresh our cache at the same time.
