## 04/16/21
  - Fixed two issues in the code - a buffering transposed issue and nhb being done twice
  - Updated results - https://wfrc.maps.arcgis.com/apps/mapviewer/index.html?webmap=9ad60c148fdd4b2fa57706fbb7bdfaa1
  - Results look much better, but still some work to do on calibration/validation
  - Reviewed some issue spots/maps and many of the previous issues have been resolved
  - Network needs some clean-up in some spots
  - Potential software enhancements
    - parallel path building
    - multiple zone loading points
    - stochastic path building 
    - saving of paths
  - Potential calibration/validation process
    - Run and review each purpose on its own
    - Identify 5 locations for each purpose to review
    - Review trip generation results
    - Review trip distribution results
    - Review path results
    - Sensitivity test each coefficient/variable in the mode - set to 0, cut in half, double, etc. - and review results
  - Good to check trips per HH, person by purpose and bike miles traveled by purpose per HH, person
    - Mark provide SACOG numbers and some ideas for calibration/validation exploration by WFRC
  - WFRC to now do calibration/validation exploration
  - We'll reconvene the project later this summer

## 04/02/21
  - Blake added long distance rec, mt bike, and split out commute/non-commute path building
  - All code in the repo for WFRC testing
  - Josh ran successfully and now working on QA/QC
  - Will produce maps of trip generation and path volumes for each trip purpose
  - We'll add logging for the OD pairs and the number of trips that share a network loading node and therefore don't load on the network
  - This will help us decide if this is a significant issue or not
  - Could also add a minimum trip distance to help with the short trips issue
  - Josh to experiment with [NUMEXPR_MAX_THREADS](https://numexpr.readthedocs.io/projects/NumExpr3/en/latest/user_guide.html) to maybe increase runtime
  - WFRC will be updating the microzones in the future, including splitting better where land use is different
  - Let's meet again in 2 weeks
  - We have some budget remaining for fixes/QA/QC/support/etc
  - Come July we'll have another phase of work to make improvements based on a few months of use

## 03/12/21
  - Blake tidied up code, example, and both repos
  - @Josh to now test
  - UDOT will be funding the project extension so add Stephanie to the calls
  - @Blake check intrazonal trip counts since fixed bug in igraph version
  - Overall results of the before and after igraph look very similar
  - New config file will include the settings for all three markets - commute, non-commute, and long distance rec
  - @Blake to finish non-commute and then start on LDR
  - @Josh to get started on creating the LDR zone fields
  - We'll get the existing design working and then work on possible improvements if resources allow

## 03/01/21
  - Model running on Josh's 32 GB computer and takes 2.5 hours
  - Josh to review outputs to make sure things look ok
  - Blake to tidy up software deliverable 
    - Update readme / docs in both repos
    - Drop old AMBAG example
    - Merge code to master (to "release")
  - Josh to make all zone variables lower case
  - What's next for the project?
    - We only have a little bit of budget remaining
    - We need to work on long distance rec market next
    - Want to show something going on in the canyons to inspire the next phase of work
    - What can we do with some limited additional funding?  
  - Bert to look for additional funds
  - RSG to spec software improvements for long distance rec according to Mark's design
  - The non-commute and mt bike markets will come in a later phase, post July 1
  - Calibration will come later
  - Josh to clean-up and share some ArcGIS online maps too

## 02/12/21
  - Discussed performance issues
  - for Josh on his windows machine, model runs in 21 hours
  - for Blake on his mac laptop, 5.5 hours
  - for Blake on Windows, took 15 hours
  - path finding step is slow; other steps about equal
  - performance difference could be [conda igraph](https://anaconda.org/conda-forge/python-igraph) versus [pip igraph](https://pypi.org/project/python-igraph/) install
  - Blake/Josh to test conda install rather than pip
  - Blake to confirm laptop runtimes and profile run to look for speed ups

## 01/29/21
  - Path builder
    - Both https://github.com/RSGInc/micromobility_toolset/tree/igraph and https://github.com/WFRCAnalytics/utah_bike_demand_model/tree/igraph updated
    - All model variable costs (bike lane/blvd coefficients, slope, etc) restored
    - Implemented node-explosion
    - The node-explosion + turn cost algorithm adds about five minutes to the graph generation step, and approximately doubles the graph’s size, but doesn't added to the path-finding runtime
    - Works on Blake's laptop with 32gb but runs out of memory for Josh's 48gb Windows machine
    - Generate demand step takes 80 minutes now and it was 7 hours before
    - Josh to try a few things:
      - Try 7.5 mi max distance instead of 10
      - Try restart with the assign demand flag argument so there's nothing extra in memory
      - Try increasing Windows swap file size - https://superuser.com/questions/793304/how-to-increase-swap-memory-in-windows
      - Maybe try Python 3.9 if nothing else works
    - Blake to add progress logging to the assign demand step to aid Josh
    - Overall we got about a 4x performance gain + a more extensible toolkit with the igraph update
  - Additional market segments 
    - We talked through Mark's updated memo
    - Classification scheme could really be townie versus performance 
    - We'll want to run the tool for 4 different configurations / segments
    - Likely order to implement: split out commute / non-commute and run as separate configurations, then add mt bike, then rec long
    - Bert/Josh to work on input data needs
    - Blake/Mark to discuss implementation plan/hours estimate
    - Then we'll reconvene to discuss next steps
    - We have around $8k budget remaining 

## 01/08/21
  - Path builder
    - igraph version of WFRC bike model running on laptop and server
    - Doesn't include turn costs currently
    - 15 minutes to build in-memory graph
    - Runs in 3 hrs on server
    - Saves paths and quickly reloads for assignment so don't re-run like previously
    - Node explosion for turns now under development
    - Will add about 250,000 links
    - Will add a node explosion T/F filter attribute
    - 3+ legs for now and Blake will update input data for testing
    - WFRC will update in the data eventually, and maybe include only signalized
    - Make sure bike pathway connectors are excluded as well
    - Take 20 minutes to get the shortest paths and then a couple hours to get the actual paths
    - We're likely looking at around 120 hours to stand up the new version
    - Blake continue on and send update next week
  - Additional segmentation
    - Mark shared the updated approach to segmentation
    - Segments are commute, non-commute, rec-long, mt bike (to trailheads)
    - Discussed a number of improvements that Mark will include in the updated memo next week
    - We plan to test these once the igraph version is stood up

## 12/18/20
  - Path builder
    - 94% of the current runtime is spent calculating shortest paths (in pure Python) so igraph in C should be much faster
    - Have network loaded and running with just link weights in igraph
    - Working in a Jupyter notebook, will commit to a new branch for team to see by next Wednesday
    - Then Blake will move on to exploding nodes to add turn costs
    - 70,000 links and 108,656 nodes
    - 12 turns per 4 leg so would add many links
    - Only need to do for nodes > 2 legs
    - Blake to summarize nodes by num legs after call
    - We're using igraph for some very large networks - the state of Washington OSM network - and it works fine
    - Could possibly revise approach a bit if needed; let's try to replicate existing results so we can confirm correctness and then possibly revise after
    - igraph has a saves path option
    - Make sure to maintain existing link ids and node ids
  - Admin
    - Next meeting moved to 1/8
    - Mark still to work on his todos

## 12/04/20
  - Runtimes
    - Ran profiler and numpy calculations are not the big hit; the network stuff is
    - Lots of info held in memory, nothing is released as we go; we accumulate everything
    - There's a tradeoff between using less memory and being as fast as possible
    - How can we get the required RAM from 48 GB to 16GB?
    - Can we step through steps, load everything, close down, free up all memory, and then go to the next step?
    - Basically, batch, loop through procedures and be mindful of memory usage without too much performance hit?
  - Migrate to igraph
    - Would help with memory needs and runtimes + maintenance
    - Will likely take about two weeks, 80 hours
    - It is well maintained, powerful, fast, and does one-to-many routing, which is what we need
    - Will use half the budget so its a big spend
    - pandanas is not well maintained and is a memory hog
    - We'll keep I/O formats the same so there is no change for the user
    - We agreed to do but we'll monitor our spend carefully so @Blake to provide update after 16 hours of work
  - Additional zone measures
    - Josh shared the new measures - bklane_len, bkpath_len, industrial, and bike_share
    - @Josh document and share for @Mark to review
    - What about trailheads for mountain biking?  The team is still discussing what to do...maybe a separate trip purpose?

## 11/20/20
  - Starting project back up again
  - What's important to get done
    - long distance rec model
    - additional bike trip generation terms
    - performance / memory usages improvements
  - We'll implement a separate cost function for long distance rec
    - Mark spec'd it out and Blake will implement
    - Doesn't penalize slope
    - Bert/Josh to prepare some analysis for next call for discussion
  - Additional bike trip generation terms
    - WFRC to attribute zones with bike lanes/path miles
    - Then either they buffer before input or we do in the tool
    - Bert/Josh to propose additional zone measures and Mark review
  - Performance
    - Model takes 48gb RAM, which is a lot
    - Would like it to run on regular computers for planners
    - Everything stored in RAM to run faster
    - Maybe we should switch to [igraph](https://igraph.org/python)?  More feature rich, fast, does one-to-many path building
    - Uses C/C++ under the hood and has an active user community
    - Let's look into storing numpy arrays as float4 instead of float8 or object or even scaled ints (*100) like DaySim
    - Blake to profile, investigate level-of-effort for numpy data changes and a migration to igraph
    - We could also re-use paths from skimming for assignment (rather than redo, which would save time)

## 09/18/20
  - Model results are looking good, thanks Josh for the analysis
  - This is our last call and we'll bill out for this phase
  - Bert going to share progress with stakeholders and invite us to a meeting
  - Blake update readme to describe all outputs and check on rec_oth and sch_univ blank fields
  - Mark draft next steps memo
    - weekend travel factors
    - trip gen include bike infrastructure
    - cost function improvements for long distance rec
    - validate with observed data
    - route building improvements / saving routes
  - Josh create bike demand (omaz-dmaz) matrix to travel model (otaz-dtaz) matrix script
  - Josh move Mark's memo into the wiki
  - The spider maps are super cool! 

## 09/04/20
  - Model up and running at WFRC and produces reasonable results
  - University trips and recreation long trips need work
  - @Blake fix these items now:
    - Make sure productions and attractions are written correctly and not flipped
    - Replace NAs (blanks) in output files with 0s
    - Write the buffered zone variables to output CSV files for debugging
  - @Mark draft a brief recreation long improvements plan:
    - Revised network and land use coding setup - extra zones and links in mile increments in canyons
    - Revised gen cost / routing setup
    - Revised trip gen setup
    - Revised trip distribution setup
    - Also likely add a non-commute gen cost / routing setup as well for non-commute (and non-rec-long) trips
  - @WFRC to test software improvements and summarize results ahead of next meeting
    - Including testing some changes to the distribution attraction variables and plotting the buffer variables
  - Project admin 
    - About $2k budget remaining
    - Next meeting 9/18 likely the last
    - Project will pause with completion of this phase and @Bert will try to spin-up a second phase

## 08/13/20
  - Project admin
    - Probably around $8k budget remaining
    - We will prioritize how to spend remaining funds as we go
  - First version comments / improvements
    - Model running at WFRC
    - Runtimes slow for all zones with 15 mi max distance
    - Trip distances are too long, 11.4 mi on average
    - @Josh to re-run with ~5 mi and report updated results since this should help with trip lengths
    - Testing the impact area buffer feature is low priority
    - Network routing not great, seems to like shortest path too much
  - Network routing and input configuration
    - @Josh is going to add updated bike_blvd, bike_path, and bike_lane attrs to the input links
    - @Blake update the configs/runner to use the new attributes
    - @Blake going to add a timestamped logger to the model
    - @Blake going to look into using max_dist instead of max_cost for trip distribution. Also maybe purpose-specific max_dist values
  - Model design
    - @Mark is going to look into weekend coefficients since Bert is mostly interested in monthly volume, not daily

## 07/22/20
  - Programming
    - Code mostly done now
    - Switched over to LADOT understanding of network and costs
    - Switched to WFRC test data
    - Will finish up with updated data from Josh
    - Plan to push to micromobility toolset repo and then utah bike demand model repo
    - Will update run scripts and docs and hopefully include the full test example as well
  - Data 
    - Josh working through Blake's request
    - We'll use the park score as a park count
    - We'll use park acres
    - We'll use link slope percent (and the software will bin it)
    - Josh add zone mixed use variable to zone data prep script
    - Next data release by end of week
  - Version one
    - Blake test everything all together next week and share with me and Josh for testing
  - Admin
    - Around $12k to $10k remaining
    - Plan to get version one done and then stop and discuss what to do with remaining budget
    - Ideas on the list:
      - Weekend trips, long distance rec trips
      - Idea to create external microzones with additional network links inside for different rec trips options - 10, 20, 30 mile loop trip
      - Additional software features

## 07/10/20
  - Design and programming  
    - Updated design memo; discuss some remaining questions with @Bert next time
    - Programming of updated design coming along.  Trip gen and dist working.  Still to do:
      - non-home-based trips
      - switch to WFRC data
      - switch to LADOT generalized cost
    - Next steps for @Blake
      - verify revisions once nhb working
      - switch to WFRC data
      - update and better parameterize gen cost calculations for LADOT approach, see existing code [here](https://github.com/RSGInc/micromobility_toolset/blob/master/micromobility_toolset/utils/network.py#L684)
  - WFRC data
    - @Josh generated a new network and needs to add to the repository
    - @Josh add CSV version of microzone data table
    - @Josh add a network node ID to each microzone in the microzone table
    - @Josh add [LADOT network variables](https://github.com/RSGInc/ladot_analysis_dataprep).  Basically create a link variable for each required link variable and any link related data for the turn attributes as well.

## 06/26/20
  - Design
    - Mark reviewed bike demand model design memo
    - Noted some differences between the SACOG region and data and the WFRC application
    - @Mark will make some updates to trip gen model based on WFRC comments and test log-linear version too to avoid negatives
    - @Mark will estimate a weekend model
    - Will have some additional asserted variables for WFRC such as buffers for bike paths/trails
    - @Mark will assert the bike trip distribution model by mid next week
    - Let's not do random sampling of destinations to start; if runtimes are an issue then this may be added/needed
    - What is a bike boulevard? Let's compare to the WFRC bike network coding and reconcile
    - Can we join node control data from OSM?
    - Need to update the project wiki design pages once memo ready
  - Data
    - Households by income group data and enrollment data from TDM now joined to the data
    - Updated trail head scoring system
    - Updated group quarters data
    - @Josh update data this week
  - Programming
    - @Blake working on implementing the trip generation and distribution model 

## 06/12/20
  - About $40k remaining in budget so we will spillover into July
  - Mark shared bike demand model design
     - trip generation regression model at maz level using demographics and accessibilities
     - for sacog, we'll use straight line distances, but for wfrc, we'll use network distances (this saves us creating network-based measures for sacog before we transfer the model)
     - we'll use distance decay logistics curves
     - we want weekend trips too
   - @Mark finish memo and estimate model next week; @Ben review and help finish memo
   - @Blake start programming the following week
   - @Josh compare WFRC network to LADOT network attributes for routing 
   - For now just best bike path by purpose (but could add more user categories later)
   - Land use data 
      - Josh continuing to make updates
      - Add income by bin and total jobs
      - @Mark helping finalize the data needs
   - Add @Chad to next meeting
   - @Josh start gathering count data for eventual joining to the network
   - Discuss Strava data needs with @Bert 

## 05/29/20
 
  - Bike demand model
    - Going to use existing SACOG parcel data and bike network and costs to minimize creating new data sets
    - Will need to assert some stuff anyway so best to get the structure and basic model developed and then transfer to WFRC
    - @Mark plan to have draft model by next call June 12th 
  - Impact area software updates
    - Diff'ing build versus base network and zone changes is working
    - Easier to use network distances than straightline distances
    - Made some updates to the base/build directories to be more intuitive
    - After we get the bike trip generation model programmed and the Utah example working, maybe we switch the network package to something more modern?
    - @Blake soon finish feature updates
  - Utah data
    - Network needed bike facilities codes so being added
    - Added park score, school code, trail head, LRT in zone, and commuter rail in zone attributes
    - Still working on student housing and lifecycle data - persons by age, income, family size, etc.
    - Need to add meta data
    - @Josh soon finish meta data, network, and maz data
    - @Mark review meta data and consistency/revisions versus SACOG data
    - @Blake to setup Utah example with existing software once data ready
  - Project admin / schedule
    - @Ben review budget at end of May and estimate hours for Mark, Blake, and Ben for June (and into July if needed)

## 05/15/20
 
  - Bike demand model
    - Mark discussed design memo
    - NDA signed so ok to share with WFRC
    - 3 step model - bike generation, distribution, assignment/routing
    - Estimating and transferring bike generation is easy
    - Can simplify trip distribution by using a gravity model instead of destination choice
    - Will use Broach gen costs being used in LA and/or Hood gen costs being used in AMBAG
    - Reviewed SACOG survey bike trip summaries and data looks good
    - Just doing step 1 and 2 with SACOG
    - @Mark make a few edits and share with project team
  - Microzone data
    - 20k zones
    - Draft data set in repo
    - @Josh add metadata to repo/wiki
    - Continue to add more fields - open space, transit stop, income distributions
    - Planning for updated data set by next call
  - No work on impact area zones feature but plan to start soon
  - Meeting moved to Fridays at 9 Pacific

## 05/01/20
 
  - Bike trip generation model
    - Mark looked into the Sacramento data and it looks promising
    - Mark got verbal ok from SACOG to use the data; just needs to sign NDA
    - @Mark to start working on model design
  - Impact area zones
    - Talked through feature described [here](https://github.com/RSGInc/micromobility_toolset/issues/3)
    - Given our new bike trip generation model, most of the modernization effort for the AMBAG model can still be used
    - @Blake to start on feature improvement next week
  - Microzone data
    - Bert working on generating the data
    - Will score recreation opportunities with a 1 to 5 score
      - parks, trailheads, etc.
    - Will include Census JTW commute mode as well
    - Proximity variables
      - Distance to rail, bus, grocery, etc.
      - We will calculate these using netbuffer
      - Max 5 miles to rail, 1 miles to bus
      - Will create a POI.csv with fields - poi_name,x,y,score

## 04/29/20
 
  - Local bike demand model
    - Regional travel demand model not the best starting point for bike trip generation
      - Too aggregate, not enough land use and bike network detail
      - HH travel survey doesn’t have enough bike trips for reliable model estimation
      - Doesn’t have bike recreation trips
    - Can use ACS commute data for work-related bike demand
      - Other utilitarian travel such as shop and school is similar
    - Recreation trips and weekend trips data like Strava is likely unreliable
    - Want to make use of future wealth of bike counters being installed
    - Want bike accessibilities model to inform the regional travel model
    - In summary, insufficient bundle of data to estimate a local model right now
  - Start with another region’s model
    - Instead, can we transfer a model from another region?
    - Sacramento has a new smartphone survey and detailed parcel and bike network model data
    - Let’s maybe estimate a bike trip generation model for Sacramento and then transfer to Utah
    - It will seed the framework for this model and can be locally modified/extended/calibrated/validated
    - San Diego and San Francisco have good data as well
    - Mark to think about options and get back to us
  - Next steps
    - @Mark to think about options and get back to us
    - @Bert look into bike intercept surveys and count data
    - Plan to have Friday meeting

## 04/17/20
  - Demand estimation design/plan
     - Discussed new [wiki page](https://github.com/WFRCAnalytics/utah_bike_demand_model/wiki/Travel-Demand-Estimation-Design)
     - Plan to start from the regional travel demand model for estimates of total bike trips and bike, walk, car mode elasticities by OD
     - Seed trips from the regional model and then allocate to microzones
     - Concern about the quality of the regional model estimates
     - Discussed some other resources
        - F&P [bike demand potential](https://docs.google.com/document/d/1s3qtb-Vymga4SBBPvyOkWiWGESdp_zuCseCOLCSqcWk/edit?usp=sharing) work and [map](http://wfrc.maps.arcgis.com/home/webmap/viewer.html?webmap=8ca837a9d3ff4b1299468e40b3eac383); @Bert talk with Nicole to learn more
        - 2012 regional travel survey (which had a bike oversample)
        - Another idea is to start with regional model bike productions by zone and allocate to microzones (and destinations) using a buffering/accessibility approach using the bike gen cost network
    - @RSG/WFRC to start working on design now and provide official data request
    - Data structures needed:
      - Regional travel demand model trip and mode utility matrices
      - MAZ data file with land use data - pop, employment, acres, enrollment, parks, etc...
      - Bike network (which we already have)
  - Model setup
    - Discussed [template setup](https://github.com/WFRCAnalytics/utah_bike_demand_model)
    - We agreed to run the tool from a python script with a main entry point and command line arguments
    - Add a script for each independent model step
    - @Josh to add network export script
    - @Josh create a wiki FAQ page
    - @Ben update bat file
  - Network
    - Elevations already in the network export from ArcGIS

## 04/03/20
  - Code modernization
    - Talked through [modernization effort](https://github.com/RSGInc/ambag_bike_model/pull/1) (invitation only) for our starting point software, the ambag bike model code 
    - Lots of improvements to get this ready for WFRC usage
    - Keep network class for now and focus on pandas for data tables, yaml for configs, runnable example for testing, input csvs, etc.
    - Split out create_bike_skim step
    - @Blake plan to finish up next week so WFRC can start looking into the updated version
  - Software packaging
    - Will finish up this modernization PR
    - Will split code into two repos:
      - wfrcanalytics\micromobility_toolset - python package with core components.  This becomes the new home of the modernized code.
      - wfrcanalytics\utah_bike_demand_model - specific bike demand model example with additional integration scripts such as ArcGIS stuff
      - Will rename rsginc\wfrc_bike_model to utah_bike_demand_model and transfer to wfrcanalytics
   - Example network
      - Josh built network input tables as csvs
      - @Blake to add csv reader in addition to sqlite and then @Josh try reading them in
      - @Ben help Josh refine the attributes required/input since MMN doesn't match AMBAG 
      - We'll revise the software to work with the wfrc example as well
   - User experience
      - The UI will be an ArcGIS toolbox with arcpy scripts to integrate with the micromobility_toolset
   - SE data
      - @Bert start thinking about how to get SE data transformed and into the tool
      - @Ben help design bike demand model step as well - it uses SE data, MAZ data, WFRC model data, etc.
   - Admin
      - Planning to complete by June 30th
      - Likely additional work later but not right after completion of this phase

## 03/20/20
  - Talked through [ambag bike model code and example](https://github.com/RSGInc/ambag_bike_model) (invitation only)
  - @WFRC to get familiar with and think about getting the multimodal network (MMN) into the required format
  - https://sqlitebrowser.org/ for SQLite DB viewer
  - Discussed improvements to modernize the code base:
    - Wrap with pandas
    - Move settings to settings file such as yaml
    - Move from SQLite to pandas hdf5 data store
    - Add comments
    - Replace network class with an open source option such as networkx, pandana, scipy.sparse.csgraph
  - @RSG to draft modernization plan
    - Tentatively agreed to keep network class for now and make pandas, yaml updates
  - Will not re-estimate bike route coefficients in this phase since no data and too much work
    - Maybe just replace AMBAG generalized cost with MMN impedance for now?
    - 2012 HH travel survey oversampled bike but market has grown since then; next survey 2022

## 03/06/20
 - Added tool [design and work flow page](Home)
 - Added [Multimodal-Network](Multimodal-Network) page
 - @Ben add needs analysis inline to the work flow steps
 - Likely going to plumb up an AMBAG style approach to get system up and running and then improve components as we can
 - @Bert work on ArcGIS data to Pandas DataFrame export
 - @RSG review network routing toolkit options to inform what we can do for network routing 
 - @RSG draft generalized cost approach given data and AMBAG and/or Broach understanding of network routing
 - @Bert continue building microzones
 - After we get network modeling approach sorted out, we'll turn to microzone data allocation

## 02/24/20
 - Create this GitHub site for code, docs, and data.
 - Use GitHub [project boards](https://help.github.com/en/github/managing-your-work-on-github/about-project-boards) for PM
 - Setup bi-weekly meetings on Friday, starting 3/6 at 2:30
 - @RSG start with model design memo / outline
 - @WFRC start with gathering up all data and sharing with RSG
 - Bob built a bike counts inventory
 - WFRC will build the geoprocessing tools interface and RSG will build the backend modeling engine and model
 - Post these notes into this wiki
 - Share model design sketch / outline ahead of time
 - Can share reading assignments / background info with WFRC as well
 - WFRC wants to keep this [page]( https://wfrc.org/programs/active-transportation/#1581378106287-e0deb138-5010) up-to-date for regional stakeholders
