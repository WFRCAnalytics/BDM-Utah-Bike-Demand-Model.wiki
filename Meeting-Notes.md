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
