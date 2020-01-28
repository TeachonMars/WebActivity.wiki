The Mission Center gets tracking from the web contents by gathering bits of data called _sessions_. In this article, we'll see how this works.

## How sessions work
A session contains these kind of values:

    {
        "time": 453,
        "progress": 100,
        "score": 67,
        "success": false,
        "points": 210
    }

It is stored in the Mission Center and, for each activity, each value is grouped and reduced to give the data that you can see in the _export by activity_. For example:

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

