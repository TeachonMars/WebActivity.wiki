The Mission Center gets tracking from the web contents by gathering bits of data called _sessions_. In this article, we'll see how this works.

## How sessions work
### The session data
A session contains these kind of values:

    {
        "time": 453,
        "progress": 100,
        "score": 67,
        "success": false,
        "points": 210
    }

It is stored in the Mission Center and, for each activity, each value is grouped and reduced* to give the data that you can see in the _export by activity_. For example:

    {
        "time": 453,
        "progress": 100,
        "points": 210
    },    {
        "time": 134,
        "progress": 60,
        "points": 104
    },    {
        "time": 328,
        "progress": 80,
        "points": 165
    }

These sessions gathered for a learner on a single activity will give the following data in the export:

    time: 915 (time is reduced as a sum)
    progress: 100 (progress is reduced as a max)
    points: 479 (points is reduced as a sum)
    launches: 3 (which is the count of sessions)

### How to send a session
Sending a session using the ToM JS library is pretty simple:

    // Initiate the session
    ToM.data.init();

    // Set the time values (which is in seconds)
    ToM.data.set("time", 453);

    // Set the progress value
    ToM.data.set("progress", 100);

    // Set the points
    ToM.data.set("points", 210);

    // Eventually send the session to the device
    ToM.data.send();
    
Every time the `send()` method is called, a new session is sent to the Mission Center. The `init()` method resets the data and prepares a new session.

## Details on data
### Time tracking
#### Data type
The `time` value represents the time spent by the learner on the content in the session as `seconds`. This value is an `integer`.

#### Reduce method
In the export by activity, the `time` spent value will be the _sum_ of all the values gathered in the sessions.

#### Special behaviors
##### Time not set in session
If the value is not set in a session, the device will automatically fill the `time` value by counting the amount of seconds between the `init()` and the `send()` calls.

##### Mobile app wake time cap
In the mobile apps, a web content can be left running when the app is put to background, or when the user receives a call. If that happens, the app evaluates the maximum time during which the web content was opened, and will limit the time sent in the session according to that maximum.

### Using progress



***

_*reduced value:_ reduction is a way to aggregate a set of values and obtain a single value using, for example, a `sum`, a `max` function, etc.