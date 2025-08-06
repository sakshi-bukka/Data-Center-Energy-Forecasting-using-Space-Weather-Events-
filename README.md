Data Center Energy Forecasting Using Space Weather Event

This project focuses on predicting data center energy consumption using data from space weather events, particularly Coronal Mass Ejections (CMEs). The model is built using machine learning and demonstrates the connection between solar activity and energy demand in critical IT infrastructure.

Objective

• Forecast energy usage (kWh) based on CME properties  
• Use machine learning to simulate the effect of solar storms  
• Support proactive energy planning in data centers  

Dataset

• Source: NASA CME event data (15 CSV files)  
• Key fields: start_time, speed, half_angle, latitude, longitude  
• Engineered features: year, month, day, hour, dayofweek  
• Target variable: energy_consumption_kWh = 500 + speed × 0.5 + noise  

Tools and Libraries

• Python  
• pandas and numpy  
• matplotlib and seaborn  
• scikit-learn  

Workflow

• Load and merge CME data from 15 CSV files  
• Clean and preprocess dataset (remove duplicates, parse dates)  
• Extract time-based features from start_time  
• Simulate target variable for energy consumption  
• Train and evaluate two models: Random Forest Regressor and Linear Regression  
• Visualize predictions, feature importance, and data patterns  

Models Used

• Random Forest Regressor – Best results for non-linear data  
• Linear Regression – Simple baseline model  

Evaluation Metrics

• RMSE – Root Mean Square Error for prediction accuracy  
• R² Score – Model performance and variance explanation  

Key Outcomes

• Built an end-to-end regression pipeline  
• Extracted insights from scientific datasets  
• Visualized data relationships using plots and heatmaps  
• Random Forest showed best predictive performance  

Why This Project Is Useful for Freshers

• Complete data science lifecycle covered  
• Unique combination of machine learning and space science  
• Strong portfolio project to explain in interviews  
• Can be deployed using Streamlit for real-time dashboards  

Future Scope

• Use NASA’s live CME API for real-time forecasting  
• Integrate actual energy data from real data centers  
• Build an interactive user interface for live monitoring  
