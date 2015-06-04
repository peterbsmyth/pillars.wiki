# API

### GET log/:date

_Returns all log entries for given date._

**Example Usage**
```
  GET log/2015-06-04
```
**Response**
```
[
  {
    id: "1077",
    pillar: "ZAZEN",
    event_date: "2015-06-04 08:15:00",
    duration: "00:25:00",
    quality: "YAY",
    notes: "Half Lotus",
    entry_utc_timestamp: "2015-06-04 12:44:36"
  },
  {
    id: "1078",
    pillar: "EAT WELL",
    event_date: "2015-06-04 08:40:00",
    duration: "00:35:00",
    quality: "YAY",
    notes: "Breakfast and Watering Plants",
    entry_utc_timestamp: "2015-06-04 14:18:13"
  },
  {
    id: "1079",
    pillar: "EAT WELL",
    event_date: "2015-06-04 09:15:00",
    duration: "01:00:00",
    quality: "YAY",
    notes: "Playing with Brandy, Playing Twenty",
    entry_utc_timestamp: "2015-06-04 14:20:29"
  }
]
```

### GET summary/:startDate/:endDate

_Returns all summary entries for given date range._

**Example Usage**
```
GET summary/2015-05-09/2015-06-03
```
**Response**
```
[
  {
    id: "110",
    event_date: "2015-05-29",
    quality: "YAY",
    notes: "",
    entry_utc_timestamp: "2015-06-01 21:33:23"
  },
  {
    id: "111",
    event_date: "2015-05-30",
    quality: "YAY",
    notes: "In being around UP so much and learning #SOCIAL skils from him it is important to note my mind is strategically capable of great things that can only be achieved by taking risks greater than he would.",
    entry_utc_timestamp: "2015-06-01 21:34:18"
  },
  {
    id: "112",
    event_date: "2015-05-31",
    quality: "YAY",
    notes: "Learned a lot about running an event from UP during meadowbrook walk",
    entry_utc_timestamp: "2015-06-01 21:34:51"
  },
  {
    id: "113",
    event_date: "2015-06-01",
    quality: "WRENCH",
    notes: "No energy. All procrastination. Stagnant feeling.",
    entry_utc_timestamp: "2015-06-01 21:35:14"
  },
  {
    id: "114",
    event_date: "2015-06-02",
    quality: "WRENCH",
    notes: "Losing creative energy is tough. Getting it back is tough.",
    entry_utc_timestamp: "2015-06-03 02:46:24"
  },
  {
    id: "115",
    event_date: "2015-06-03",
    quality: "YAY",
    notes: "Walking, being outside, and exercising made today a yay.",
    entry_utc_timestamp: "2015-06-03 21:54:24"
  }
]
```

### PUT log/:id

_Updates log entry given id._

**Example Usage**
```
...
```
**Response**
```
...
```

### PUT summary/:id

_Updates summary entry given id._

**Example Usage**
```
...
```
**Response**
```
...
```

### POST log/

_Adds log entry._

**Example Usage**
```
...
```
**Response**
```
...
```

### POST summary/

_Adds summary entry._

**Example Usage**
```
...
```
**Response**
```
...
```

### DELETE log/:id

_Deletes log entry given id._

**Example Usage**
```
...
```
**Response**
```
...
```

### DELETE summary/:id

_Deletes summary entry given id._

**Example Usage**
```
...
```
**Response**
```
...
```
