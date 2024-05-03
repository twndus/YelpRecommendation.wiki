- Didn't finish what we planned
    - Sunghong - a bit of EDA?
    - Jooyeon - a bit of EDA?
- Preprocessing
    - ID mapping
    - Also map feature information with IDs # Need to see what features to use through EDA
    - Save to files
- Complete the above tasks and submit PR https://github.com/twndus/YelpRecommendation/issues/3
    - Create an issue
    - Work on each branch from individual branches (2-L-preprocess, 2-J-preprocess) data/data-preprocess-L.py
    - Submit PR to issue branch (2-preprocess)
    - Merge from the merged issue branch to main
- Progress by Monday 4 PM (Preprocessing and EDA)
- Change the data storage method considering the confidence level
    
    ```python
    yelp_2019.tsv
    user_id business_id rating
    1 2 5
    2 4 4
    ...
    ```
    
    - No need to align with S3Rec. It's better to reorganize it to fit our purpose.
- Tasks for next week
    - Create a pipeline # Refer to MovieRec # 8 hours?
    - Pair programming for CDAE
    - Review the CDAE paper: Not necessarily in detail, but let's study to understand why this structure is effective and what structure it consists of. (Share before pair programming)
