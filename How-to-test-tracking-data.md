# Introduction
Let's say you have a SCORM content, whether it has been created from a SCORM authoring tool or crafted by a development team. Before you publish it to your audience, you need to test it to make sure it behaves as expected in the Teach on Mars environment. If you have access to the Mission Center, you already have everything you need to do that. That's what we're going to do in this article.

# What do I need
* Admin access to the client's Mission Center and rights to create a training course and edit its content
* Learner access to the application

# Testing step by step
Let's assume that the content works well [interface-wise](https://github.com/TeachonMars/WebActivity/wiki/How-to-test-a-web-activity) and that it's already accessible in the app. Now we're going to focus on the tracking data testing.

## What to test
The important data to test is:
* time spent
* launches (or attempts)
* progress
* success and score
* points

For each of these values, we're going to see how we can detect any wrong behavior, but first there's no harm in reading (again?) the [Web activity documentation](https://github.com/TeachonMars/WebActivity/raw/master/doc/ToM%20Web%20Activity%20documentation.pdf), especially the sections **How to use sessions properly** and **SCORM implementation**.

## Test Time spent and launches

Quick reminder: Every time a session is sent to the Mission Center (using either the `ToM.data.send()` method or the `Terminate()` SCORM function), a new _launch_ is counted and the session time is added to the cumulated time on the activity.

First you need to know how and when the content is supposed to send a session to the Mission Center. Usually, the session is initiated when the content is opened, and the session is sent when the content is closed. So let's assume the content works this way.

### Test Scenario

1. Launch the activity
2. Browse the content for a while (a few seconds, let's say 10 seconds)
3. Close the content

Now, what we expect in the Mission Center should be:
* Time spent: 10
* Launches: 1

Because that's _one session_ of _10 seconds_ spent in the content.

### How can we check that?

The best way to check this information in the Mission Center is through the **export by activity**. Find the row relating to the activity you are testing and the learner account which you are testing with.

* What does the column `Time (sec)` say?
* What does the column `# launches` say?

### Troubleshooting

**There are no launches registered** or 
**the time spent is 0**: the content hasn't sent any session. It could be because:
* the phone has no Internet access and could not send the session to the Mission Center
* the content doesn't call `ToM.data.send()` or `Terminate()`

In this case, a fix on the content is necessary.

**There are more launches than expected** and 
**the time spent is way too high**: the content has sent more sessions than expected. If it's a SCORM content, you can check this using [SCORM Cloud](https://cloud.scorm.com/), or either way, in the [simulator](https://github.com/TeachonMars/WebActivity). If the content behaves correctly during those tests, there might be an issue with the Teach on Mars platform, please contact our support team. If not, then the content probably calls multiple `ToM.data.send()` or `Terminate()`, it needs to be fixed.


**The time value is way greater than expected** but 
**the number of launches is right**: If this happens, then the content must be sending one session containing an incorrect time value. Maybe the content is sending time in milliseconds instead of seconds, or the way the time is computed is incorrect.

Reminder: the time should be the number of seconds spent in the content.

## Test the progress and completion

First, a lexical reminder: when we talk about progress here, we refer to the progress measure through the course, it is a percentage. The completion, is whether the course has been completed by the learner or not. In Teach on Mars, the course is considered completed when the progress value reaches 100%. 

NB: declaring a course as _completed_ in SCORM sets the progress to 100% in Teach on Mars.

Before testing, you need to know what kind of progress measure and completion information the content is supposed to send.

### Test scenario: intermediate progress
NB: ONLY if your content is supposed to track progress measure (progress between 0 and 100%)

* Launch the content
* Browse it up to a point where the content is supposed to send a know progress measure (let's say 10%)
* Leave the content

### Check the data
Export the data of the training course by activity and check the line corresponding to the activity and the learner account you're testing with. 
* In the _progress_ column you should see: 10

### Troubleshooting

**There are no launches registered** or 
**the time spent is 0**: the content hasn't sent any session. It could be because:
* the phone has no Internet access and could not send the session to the Mission Center
* the content doesn't call `ToM.data.send()` or `Terminate()`


**The progress column doesn't show the right value**: Is it far from what you expected ? Could it be a misinterpretation of what the content is supposed to do?

Or maybe there is an issue with how the content is computing the progress measure.


### Test scenario: completion

* Launch the content
* Do it all the way through
* Leave the content

### Check the data
Export the data of the training course by activity and check the line corresponding to the activity and the learner account you're testing with. 
* In the _progress_ column you should see: 100

### Troubleshooting

**There are no launches registered** or 
**the time spent is 0**: the content hasn't sent any session. It could be because:
* the phone has no Internet access and could not send the session to the Mission Center
* the content doesn't call `ToM.data.send()` or `Terminate()`


**The progress column doesn't show the right value** but
**the launch is registered**: You should check how the content is recording the completion. Does it your SCORM's _ lesson_status_ or _completion_status_? If so, you should check your content in [SCORM Cloud](https://cloud.scorm.com/). Is it using the Teach on Mars JS Library ? if so, please refer to the [Web activity documentation](https://github.com/TeachonMars/WebActivity/raw/master/doc/ToM%20Web%20Activity%20documentation.pdf).


