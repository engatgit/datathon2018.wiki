Welcome to the datathon2018 wiki!

What is a Datathon?
You work for an analytics consultancy that is pitching to a client for a major piece of work. The client collects data as a by-product of its operations and wants to see if any business value can be extracted from it. You have been given 2 months to demonstrate the potential usefulness of the data and put together findings to present to the client
•Come up with useful insights from the data – there is no set task
•Continue working with your team and submit a slide deck before 3pm, Sun 23rd Sept

•We will be asking for a 3 minute video to be submitted for the insights and ‘Data2App’ comps to assist in pre-selection of teams to present at the conference


Datathon 2018 Research

Competition Dataset: Myki


Purpose: A document to share useful background information and external data sources for the competition.


Potential business/strategic questions:
•How should PTV extend and invest in their network


•Calculate the economic benefit of extending the free tram zone


•Improving transport availability during peak times


•How could PTV use this data to minimise fare evasion? Eg is evasion rate higher in lower SEIFA areas,


•What are seifa areas?


• shorter trips, night time?


•Does the number of people taking transport at any given time exceed the legal regulations limiting standing numbers? Could PTV be liable for this?


•How does the availability of alternative modes of transport (eg more bike racks, train as well as tram, highways) impact upon congestion and speed of journeys?




Macro-themes
•What are the most pressing issues for public transport 


•How to take cost out


•Operational issues 


◦how people react in an emergency eg flooding 


◦Need a list of emergancies that cover the time period


◦How to respond to planned disruptions eg infrastructure 


•How to improve customer experience 


•Reduce wait times and travel times?




Information to find out
•Who is the specific client/stakeholder and what are they interested in knowing




Data Limitations: 
•Overall


◦What happens when you lose a Myki? Does this affect our data how do we measure myki loss vs changes on behaviour? Maybe similar to total loss? Overall attr rate .. vs unknown loss?


◦

•Train


◦Increased fare evasion at stations without gates


•Tram


◦Free tram zone obscures touch on/off data


•Bus




Analytics:


Ratios & figures to compute:
•Trips/Week


•No. of passengers on a given train at a given time


•No. of passengers on a given bus at a given time 


•No. of passengers on a given tram at a given time




Overlays:
•Google Maps 


•Socio-Economic Indexes for Areas (SEIFA)


•Population Maps


•Melbourne CBD foot traffic


•MIT / university research papers - international case studies 




External Data:
•https://www.data.vic.gov.au/data/group/transport


•https://www.data.vic.gov.au/data/dataset/ptv-timetable-api


•http://stat.data.abs.gov.au/




Analyzing Large-Scale Smart Card Data to Investigate Public Transport Travel ...
PDFhttps://www.omicsonline.org › open-access




Rstudio server

http://datathoncrew.australiasoutheast.cloudapp.azure.com/rstudio/

testuser

testuserpassword


Build view of trains based on touches?

How many ppll missed the timetabled time?

To connect the fileshare to rstudio server


sqlcmd  -s datathonsqlserver.database.windows.net,1433 -d DataThondata -U  dbadministrator@datathonsqlserver


sudo mount -t cifs //datacrewfiles.file.core.windows.net/datathonfileshare /mnt/datacrewfileshare -o vers=3.0,username=datacrewfiles,password=L/joOrBwjapZLAGQ3n1VHNdqYj14MtefERheW4IDbGRkVLFqJXMmil7v4Fg9gZTqWxKBB+8ZliwvKYmirf2nJA==,dir_mode=0777,file_mode=0777,serverino

sudo service apache2 restart


python import_gtfs_to_sql.py path/to/gtfs/data/directory nocopy


sqlcmd  -S datathonsqlserver.database.windows.net -d DataThondata -U datathonadmin -I





