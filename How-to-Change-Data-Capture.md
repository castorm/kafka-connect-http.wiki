### Introduction
Given the nature of the transport we are using, we can't just subscribe to changes on a HTTP resource, we have to poll for them, that is retrieving changes periodically, in different requests.

On the other hand, capturing changes on a given data set requires being able to _identify what has changed_ since last time we polled.

In order to identify what has changed, it helps categorizing data sets in:
*   **Immutable**: Data is only _appended_, not _modified_
*   **Mutable**: Data is _appended_ but also _modified_

### CDC on immutable data sets
Data in an immutable data set is ordered (clustered) naturally by the timestamp at which data is appended. Depending on the data system it might even provide a monotonically increasing offset which improves on the timestamp by guaranteeing uniqueness.

#### Requirements
*   Every datum in the data set contains a notion of unique offset/timestamp
*   Data set can be queried from a given unique offset/timestamp
*   Data set can be queried sorted by such unique offset/timestamp