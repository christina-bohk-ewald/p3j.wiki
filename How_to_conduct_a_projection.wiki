= How to conduct a projection =

To set up a new projection, you click in the menu on //File/New projection//.

{{images/screen_a_new_projection.png|Creating a new Projection}}

In the pop-up dialog box //Define New Projection// you have to enter a name for your new projection (for identification in the database), and you have to determine the number of years to be projected over the projection horizon, the number of descendant generations you want to consider for the immigrants and emigrants, and the number of single age classes. For instance, if you want to project a population from age zero to age 95+, you have a total of 96 single age classes.

In a next step, you change to the tab //Projection// on the left, where you can further edit your population projection. On the left, you can see a tree that shows all model parameters in a hierarchy: for each subpopulation, you have to enter assumptions for mortality, respectively for the //survival probability in the open-end age class//, the //infant probability of dying//, and the //survivors at age x//. For fertility you have to enter assumptions for the //age-specific fertility rates// and for the //proportion of male live births//. Additionally, you have to enter assumptions for the //year-end population of the whole population in the jump-off year//, and you have to enter assumptions about the //total number of immigrants and emigrants//. Almost all assumptions are a data matrix with dimension //x// times //t// that contain expected future values over //x// ages and //t// years. Exceptions are model parameters whose assumptions are only for one or no single age class.  

If you want to set correlations among certain assumptions, you have to determine accordant //Settypes// first. A Settype comprises model parameters for whom you expect plausible combinations (in a projection trial). For instance, if you expect similar mortality over all subpopulations, then you should create a Settype Mortality that comprises all mortality model parameters, i. e. //survivors at age x// and //survival probability in the open-end age class// for each subpopulation. You can create a Settype via a click on the button //New Settype// on the right.      

{{images/screen_b_new_settype.png|Creating a new Settype}}

In the pop-up dialog box //Create New Settype// you enter a name for the Settype and you transfer the model parameters from the general list on the right to the Settype list on the left via the arrow buttons. Please note, that you can assign a certain model parameter to only one Settype.  

To ensure similar mortality assumptions in each projection trial, you also have to create //Sets// for the Settype Mortality. For instance, a first Set could contain assumptions with only lower mortality, whereas a second Set could contain assumptions with only higher mortality for all subpopulations. To create a Set for the Settype Mortality, you select the Settype in the tree on the left and then you click on the button //New Set// on the right.  

{{images/screen_c_new_set.png|Creating a new Set}}

In the pop-up dialog box //Create New Set// you enter a name for the Set and you have to assign an occurrence probability to this Set. For instance, if you expect that the first Set with only lower mortality is more likely than the second Set with only higher mortality, you can assign a higher occurrence probability to the first Set. The only constraint here is that the occurrence probabilities of all Sets of a certain Settype have to sum to one. If they fail to do so, the p3j adjusts them proportionally.

To enter a single (mortality) assumption for a certain subpopulation, you select it in the tree on the left and then you click on the button //New Assignment//.

{{images/screen_d_new_assignment.png|Creating a new Assignment}}

In the dialog box //General Information// on the right you can enter a name for this new assignment as well as your expected occurrence probability. The only constraint here is that the occurrence probabilities of all assumptions of a certain model parameter (in a Set) have to sum to one. If they fail to do so, the p3j adjusts them proportionally. Additionally, you can determine a standard deviation. If your standard deviation deviates from zero, your assumption is representative, meaning that your assumed values can be stochastically changed when the assumption is randomly chosen in a projection trial. The scale of the employed stochastic (normal) variation is proportionate to your standard deviation value.

In the dialog box //Summary// on the right you can enter your concrete assumption values in the tab //Data// over age //x// and time //t//. You can check your entry quickly with a graphical visualization of your assumed values in the tab //Plot//. 

To save all your information regarding a new assignment you have to finally click on the button //Apply// on the right.

When you have entered all assumptions you have to determine the number of trials to be conducted as well as the number of parallel threads to use for execution in the dialog box //Edit Execution Preferences// that is displayed when you click on //File/Execution Preferences...// in the menu. You can also determine the computational mode, i. e. a Monte-Carlo simulation or a (quasi-)exhaustive mode there.

{{images/screen_e_exec_prefs.png|Execution Preferences}}

Now you can start your population projection via a click on the button //Run//, identifiable through the white arrow on the green background, in the top left of the graphical user interface.  

When all projection trials have been computed, you can change to the tab //Results//.
Here you can find all results ordered by trial number.

{{images/screen_f_results.png|Results}}

To store fundamental results in a folder on your computer, you have to select //Overall Results// in the tree on the left and you have to click on the button //Export Data// on the right. This folder will contain basic output quantities like the year-end and the year-mid population counts by single age for each subpopulation in a //comma separated value// file, in subfolders ordered by projection trial number.     
 
To store a summarized projection outcome in a clear and user-friendly format in a folder on your computer, you have to select //Overall Results// in the tree on the left and you have to click on the button //Aggregate Data// on the right. The created export folder will contain output densities for multiple output quantities that aggregate results over all projection trials. For instance, you can find the year-end population of the male natives for several quantiles. Next to year-end and year-mid population counts you will also find additional quantities like the Old Age Dependency Ratio. All data are written in //comma separated value// files so that you can easily load them in any software tool you prefer for data analysis. 

This should be enough to get you started. We also plan to upload a concrete sample projection soon.

All that remains for us to say now is: Enjoy the PPPM/p3j when conducting probabilistic population projections, and please fell free to contact us when you have any questions.
