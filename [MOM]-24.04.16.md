### 24.04.16 (10:00)

- Tasks
    - Decide what to do
        - Consolidate data
        - Gather recommendation models learned into one repository
- Resources (Use interchangeably, thereafter, unknown)
    1. AWS SageMaker 50 hours in a month (Try using multiple instances) (id123**+202404**@gmail.com)
    2. GCP $300 in a year
    3. Azure $200 in 30 days
- Duration
    - 24.04.16 ~ 24.05.31 (Approximately 1.5 months)
- Timeline
    - 24.04.16 ~ 24.04.21 Planning, server setup, repository configuration
    - 24.04.22 ~ 24.05.31 Implementation
        - CAR
            - FM: pair-programming
            - FFM: s
            - DeepFM: j
            - Wide & Deep
- Ground Rules
    - Continuously update README or documentation whenever a model or feature is added
    - Decide on a baseline model or distinctive model for each task, implement in pairs, and review PR for others to implement desired models
    - Experiment management: MLFlow
    - Code management: GitHub
- Data Selection
    - Pinterest
    - Amazon beauty, game, book
    - Yelp
        - https://arxiv.org/pdf/2312.10325v2.pdf (sequential)
- Directory or Module Structure?
    - Code organization by model?
    - I want to run FM.
    - Main config
    
    ```bash
    # architecture
    .
    README.md
    requirements.txt
    train.py
    inference.py
    
    configs/
      train_config.yaml
      inference_config.yaml
      
    datasets/
    #	BaseDataset.py              # abstraction
    	DataPipeline.py
    	AEdatasets.py
    	FMdatasets.py
    	
    models/
    	BaseModel.py                 # abstraction
    	AutoEncoder.py
    	FactorizationMachine.py
    	
    trainers/
      BaseTrainer.py               # abstraction
    	AEtrainer.py
    	FMtrainer.py
    	
    loss.py
    metric.py
    utils.py
    
    ---
    
    saved/
      train-results/
    	  AutoEncoder-l0.2345-240416006143/      # runname
    		  best-model.pt
    		  train.log
    		  
      results/
        AutoEncoder-l0.2345-240416006143.csv   # runname
    ```
