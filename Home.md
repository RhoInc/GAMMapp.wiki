<h1> <b> Longitudinal and seasonal patterns using <a href="https://cran.r-project.org/web/packages/mgcv/index.html">
            mgcv::gamm() </a> </b> </h1>  
            <p> While many smoothing options are available using SAS and R plotting libraries, the <code> mgcv </code> 
            package offers an advantage to those who are interested in making inference or publishing their results.  
            The <code> mgcv </code> package offers both generalized additive models and generalized additive mixed models, 
            suiting both cross sectional and repeated measures data sets.  Many outcome distributions are accommodated, 
            as well as various model parameters. 
            </p> <p> The results of these models can be visualized by plotting the predicted values of the fixed effects terms.
            These visualizations are useful within clinical trials research, where data is often collected over time and/or seasonal patterns are studied.  Additionally,
            nested models can be compared using anova() to assess the significance of different parameters or smoothed
            terms.  </p>
            <p> Crafting your model is somewhat of an art. It is helpful to begin with a linear 
            representation of the data and slowly add complexity. For this purpose, this app offers a side-by-side linear and 
            non-linear model for comparison purposes.  Occasionally, convergence issues arise, a signal to  
            take a step back in the level of complexity. Having the graphic available at the time of modeling is very helpful 
            to ensure the appropriate smoothing term is selected. The app also accomodates cross sectional data, if no random effects are selected. Packages utilized by this
           app include: <code> shiny </code>, <code> tidyverse</code>, <code> ggplot2</code>, <code> mgcv</code>, 
           <code> shinyBS</code>, <code> lme4</code>, and <code> AICcmodavg</code>. The default data for this app is the <a href="https://www.hsph.harvard.edu/fitzmaur/ala2e/toenail.txt">toenail</a> dataset.  Feel free to upload your own data and try it out!
            </p>  <p>I would like to continue to develop this app so it can be both educational and useful to the common statistician.
            </p> 
            <p> Please contact
             <a href="mailto:rebecca_krouse@rhoworld.com?Subject=Longitudinal%20Model%20App" target="_top">Becca Krouse</a> 
           with any comments or suggestions. </p>
