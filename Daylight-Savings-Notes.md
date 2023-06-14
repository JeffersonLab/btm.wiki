## Overview
The time accounting app requires saving one or more records per hour during machine operation and an enormous amount of complexity arises due to [Daylight Savings](https://en.wikipedia.org/wiki/Daylight_saving_time).  JLab is located in timezone 'America/New_York', which means once a year there are two hours that have the same wall clock hour reading.  For example 1 AM November 4th 2018 is an ambiguous date in our timezone because there are two such hours.  The minimum information to disambiguate is to apply either an EST or an EDT qualifier.



## See Also
  - https://github.com/JeffersonLab/wave/wiki/Timezone-Notes
  - https://docs.oracle.com/en/database/oracle/oracle-database/21/nlspg/datetime-data-types-and-time-zone-support.html#GUID-5BC5D2C1-6506-49BE-8177-F743A46FDC09