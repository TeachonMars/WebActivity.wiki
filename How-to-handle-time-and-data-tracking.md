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
Progress is used to measure how far the user is in a web content. In Teach on Mars activities, progress has a slightly different meaning depending on the type of activity. In a course, the progress is any value between 0 and 100% and represents the actual progress of the learner in the course. But with games activities, a session is sent only if the learner finishes a game session, and the progress will be set to 100 (meaning the game has been done by the learner).

#### Data type
The progress is a value between 0 and 100.

#### Reduce method
In the export by activity, the progress value will be the maximum of all the progress values sent to the Mission Center. Which means the export show the furthest the learner went to in a web content.

An activity with progress 100% will be considered _completed_.

### Score
The score represents the result of a learner to an assessment.

#### Data type
The score is scaled from 0 to 100.

#### Reduce method
In the export by activity, the score value will be the highest score reach by the learner on the activity.

### Success
The success goes hand in hand with the score but it shows whether the learner has succeeded at the activity during this session.

#### Data type
The success value is a boolean (true or false).

#### Reduce method
In the export by activity, the success value will be `true` if there was at least one session with `success=true`.

### Points and ranking
Points are given to learners as incentive through the ranking that is fed by those points.

#### Data type
Points value should be a positive integer. There is no limit to how many points your can put in a session, but it's better if it's consistent with points given by standard Teach on Mars activities.

#### Reduce method
In the export by activity, points values is the sum of all points gathered in all sessions.


***

_*reduced value:_ reduction is a way to aggregate a set of values and obtain a single value using, for example, a `sum`, a `max` function, etc.