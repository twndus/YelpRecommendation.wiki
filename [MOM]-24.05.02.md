- [x] Approve https://github.com/twndus/YelpRecommendation/pull/6
- [x] Set up the pipeline
    - Create directory structure
    - Specify in abstract classes (→ Divide work and code separately, PR)
- [ ] Write DataPreprocess README
    - In the case of some features of users and businesses (total rating), do not utilize due to Data Leakage

Next Tasks

- [ ] Implement assigned parts
- [ ] Write DataPreprocess README
- [ ] Understand CDAE for implementation

Until (?) Tomorrow afternoon 4 PM → Saturday 10 AM?

---

CDAE

- probability prediction
- user split
    - random split
        
        
      ![image](https://github.com/twndus/YelpRecommendation/assets/35794681/9053cd14-a0f1-4134-bbdb-23c43efb4a0b)
       split method in CDAE paper
        
    - Does the data heavily depend on the sequence?
        - Yelp: Restaurants visited by users
        - Will users visit similar restaurants to those visited recently?
    - Temporal User Split
        - It's not about time, it's about sequence.
        - Let’s say a user visited ABCDE businesses
            - random split: train-ADE test-BC
            - temporal user split: train-ABC test-DE
            - Data leakage ?
- Data Leakage
    - Aggregate information → If done in sequence, leakage occurs
    - Information that should only be provided during testing is also provided during training.
        - Can information about BC be included in ADE? → Should not be divided like this
    - In competitions, since the results are not actually served to users, it doesn't matter, but in actual services, performance evaluation is done after model deployment, so it is a Temporal Global Split if done correctly.
    - It is possible to evaluate whether the recommendation model works well for each user in Temporal User Split, but if there is a global trend, data leakage is inevitable.
        
        → Example> There are restaurants trending in October 2019. Some users visit a lot only in the first half of 2019, and some users visit a lot only in the second half of 2019.
        
    - Check the data with EDA.
        - If there is a peak in consumption trends across all items,
        - If there is a trend → Temporal Global Split
        - If there is no trend → Temporal User Split
    - If the decomposition of time series shows a strong consumption trend of items, do global split, otherwise do temporal user split.
- Implement all three functions when implementing the pipeline.
    - random user split
    - temporal user split
    - temporal global split
