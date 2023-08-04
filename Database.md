### Database 
- The database name is ```PATDB.mdb``` and MUST be stored in the same working folder as the EXE. The EXE should be named ```PAT-2023.exe```.
- The database stores information about places, cliamtes and news. The database also stores temperature and rainfall data.
The structure of the database is as follows:

***

### Database Tables 

**tblPlaces**                                                                       
| Field | Description |
| --- | --- |
| Place_ID | Primary Key |
| Place_Name | Name of the place |
| Climate_ID | Foreign Key - links to ```tblClimates``` |
| Province | Province of place |
| Maritime | Is the place maritime or not? |
| Population | Total population of the place |
| Image_Location | Location of the image of the place |
| Established | Date of place establishment |
| Description | Description of the place |

**tblClimates**
| Field | Description |
| --- | --- |
| Climate_ID | Primary Key - Koppen Code |
| Koppen_Name | Koppen Climate Name |
| Short_Description | Short description of the climate |
| Rainfall_Season | What season rainfall occurs in this climate |
| Heat_Level | How hot the climate gets |
| Rainfall_Type | Type of rainfall |
| Climate_Group | Koppen Climate group |
| Long_Description | Longer description of the climate |

**tblNews**
| Field | Description |
| --- | --- |
| Article_ID | Primary Key |
| Place_ID | Foreign Key - Links to ```tblPlaces``` |
| Article_Headline | Headline for the article |
| Source | URL of the article |
| Date_Published | When the article was published |
| Author | Author of the article |
| Source_Name | Source of the article |
| Marjor_Event | Is the event major or minor? |
| Article_Body | Full article body |

**tblTemperature**
| Field | Description |
| --- | --- |
| Temp_ID | Primary Key |
| Place_ID | Foreign Key - Links to ```tblPlaces``` |
| Record_High | Headline for the article |
| Record_High_Year | URL of the article |
| Record_Low | When the article was published |
| Record_Low_Year | Author of the article |
| * 2010 - 2022 | Temperature averages (C) for 2010 - 2022 |

* 2010 - 2022 are each individual fields.
 
**tblRainfall**
| Field | Description |
| --- | --- |
| Rainfall_ID | Primary Key |
| Place_ID | Foreign Key - Links to ```tblPlaces``` |
| Record_High | Record Amount of Rainfall (Max) |
| Record_High_Year | Year of Max record |
| Record_Low | Record Amount of Rainfall (Min) |
| Record_Low_Year | Year of Min record |
| * 2010 - 2022 | Rainfall averages (mm) for 2010 - 2022 |

* 2010 - 2022 are each individual fields. 
***