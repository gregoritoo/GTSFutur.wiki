fit(self, df, look_back, freq_period, verbose=0, nb_features=1, nb_epochs=200, nb_batch=100, nb_layers=50,attention=True, loss="mape", metric="mse", optimizer="Adamax", directory=r"."):  
--------------------------------------------------------------------

    
        This function take the data , make the preprocessing steps and train the models by training the three models on different thread.
        Parameters.   
        ----------
        df : dataframe.   
            with a time columns (string) and y the columns with the values to forecast.   
        -look_back : int.  
            size of inputs .  
        -freq_period : int.   
            size in point of the seasonal pattern (ex 24 if daily seasonality for a signal sampled at 1h frequency).  
        -verbose : 0 or 1. 
            If 0 no information printed during the creation and training of models.  
        -nb_features :int, optional. 
             output size. The default is 1.  
        -nb_epochs : int, optional. 
             The default is 50.    
        -nb_batch : int, optional. 
            DESCRIPTION. The default is 100.  
        -nb_layers : int, optional. 
             The default is 50.  
        -attention : Bool, optional. 
            Either use or not the attention layer. The default is True.  
        -loss : str, optional. 
            loss for evaluation error between input and output . The default is "mape".  
        -metric : str, optional.  
            metrics for evaluation the training predictions. The default is "mse".  
        -optimizer : str, optional.  
            Keras optimizers. The default is "Adamax".   
        -directory : str, optional. 
            directory path which need to end by "/". The default is r".".   
        Returns
        -------
        None.
        ________


fit_whit_UI(self, df, verbose=0, nb_features=1, nb_epochs=200, nb_batch=100, nb_layers=50,attention=True, loss="mape", metric="mse", optimizer="Adamax", directory=r"."):  
--------------------------------------------------------------------

        First open a Matplotlib canvas where you can select the seasonal pattern with your mouse
        and then take the data , make the preprocessing steps and train the models whitout multi-threading
        Parameters.   
        ----------
        df : dataframe.   
            with a time columns (string) and y the columns with the values to forecast.    
        -verbose : 0 or 1. 
            If 0 no information printed during the creation and training of models.  
        -nb_features :int, optional. 
             output size. The default is 1.  
        -nb_epochs : int, optional. 
             The default is 50.    
        -nb_batch : int, optional. 
            DESCRIPTION. The default is 100.  
        -nb_layers : int, optional. 
             The default is 50.  
        -attention : Bool, optional. 
            Either use or not the attention layer. The default is True.  
        -loss : str, optional. 
            loss for evaluation error between input and output . The default is "mape".  
        -metric : str, optional.  
            metrics for evaluation the training predictions. The default is "mse".  
        -optimizer : str, optional.  
            Keras optimizers. The default is "Adamax".   
        -directory : str, optional. 
            directory path which need to end by "/". The default is r".".   
        Returns
        -------
        None.
        ________

fit_whitout(self, df, look_back, freq_period, verbose=0, nb_features=1, nb_epochs=200, nb_batch=100, nb_layers=50,attention=True, loss="mape", metric="mse", optimizer="Adamax", directory=r"."):  
--------------------------------------------------------------------

    
        This function take the data , make the preprocessing steps and train the models whitout multi-threading
        Parameters.   
        ----------
        df : dataframe.   
            with a time columns (string) and y the columns with the values to forecast.   
        -look_back : int.  
            size of inputs .  
        -freq_period : int.   
            size in point of the seasonal pattern (ex 24 if daily seasonality for a signal sampled at 1h frequency).  
        -verbose : 0 or 1. 
            If 0 no information printed during the creation and training of models.  
        -nb_features :int, optional. 
             output size. The default is 1.  
        -nb_epochs : int, optional. 
             The default is 50.    
        -nb_batch : int, optional. 
            DESCRIPTION. The default is 100.  
        -nb_layers : int, optional. 
             The default is 50.  
        -attention : Bool, optional. 
            Either use or not the attention layer. The default is True.  
        -loss : str, optional. 
            loss for evaluation error between input and output . The default is "mape".  
        -metric : str, optional.  
            metrics for evaluation the training predictions. The default is "mse".  
        -optimizer : str, optional.  
            Keras optimizers. The default is "Adamax".   
        -directory : str, optional. 
            directory path which need to end by "/". The default is r".".   
        Returns
        -------
        None.
        ________

### fit_predict_without_dec(self, df, look_back, freq_period, len_prediction, verbose, nb_features=1, nb_epochs=50,nb_batch=100, nb_layers=50,attention=True, loss="mape", metric="mse",optimizer="Adamax"):  
      Train the model whitout multi processing and without décomposition
        Parameters.   
        ----------
        df : dataframe.   
            with a time columns (string) and y the columns with the values to forecast.   
        -look_back : int.  
            size of inputs .  
        -freq_period : int.   
            size in point of the seasonal pattern (ex 24 if daily seasonality for a signal sampled at 1h frequency).  
        -verbose : 0 or 1. 
            If 0 no information printed during the creation and training of models.  
        -nb_features :int, optional. 
             output size. The default is 1.  
        -nb_epochs : int, optional. 
             The default is 50.    
        -nb_batch : int, optional. 
            DESCRIPTION. The default is 100.  
        -nb_layers : int, optional. 
             The default is 50.  
        -attention : Bool, optional. 
            Either use or not the attention layer. The default is True.  
        -loss : str, optional. 
            loss for evaluation error between input and output . The default is "mape".  
        -metric : str, optional.  
            metrics for evaluation the training predictions. The default is "mse".  
        -optimizer : str, optional.  
            Keras optimizers. The default is "Adamax".   
        -directory : str, optional. 
            directory path which need to end by "/". The default is r".".   
        Returns
        -------
        None.
        ________
