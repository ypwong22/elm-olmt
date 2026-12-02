For FATES API 43+ :

Ryan developed a patch to convert the parameter file to JSON format. Instructions for using the patch are in the file header:
fates_params_2BTE_tryv1_LongoKowalczyk_corrSLA_vcmax4055.json

Important! Note that several model switches that were parameters are now namelist options:
use_fates_daylength_factor = .true.    
fates_hydro_solver = '2D_Picard'        
fates_leafresp_model = 'atkin2017'      
fates_cstarvation_model = 'exponential'       
fates_radiation_model = 'norman'         
fates_regeneration_model = 'default'"

fates_params_2BTE_tryv1_LongoKowalczyk_corrSLA_vcmax4055.json is the corresponding parameter file.

I have made one further parameter change relative to the previous (API 37) version, which was to tune fates_allom_la_per_sa_int to give a better match between modeled and observed sapflow at BIONTE. The updated values are:
fates_allom_la_per_sa_int = 0.1739130435, 0.12779552715 .

Working citation:
Kowalczyk, J., Longo, M., Koven, C., Needham, J., Knox, R., Xu, C., Robbins, Z., Fang, Y., Chambers, J., Lemieux, Carroll, N, G., Bonal, D., Brando, P., Burban, B., Mahli, Y., Oliveira Junior, R.C., Pastorello, G., Saleska, S., Santos da Silva, C., Silva, R.,Zhang, H., Multiscale benchmarking of FATES-Hydro simulations across the Amazon ecoregion with data-driven plant functional types, In prep. for submission to GMD. 

Contact: jenniferkowalczyk@lbl.gov

--------------------------------------------------------------------------------------

Changes for fates_params_api37_MLongo_TRYv1_2PFT_correctSLA_vcmax40.55.nc :

* This version works with FATES API 37 (sci.1.80.11_api.37.0.0)
* Changed fates_mort_hf_flc_threshold = 0.6, 0.8 (was fates_mort_hf_flc_threshold = 0.5, 0.5) so that thresholds for hydraulic 
  failure mortality are equivalent for Hydro off and Hydro on.

_____________________________________________________________________________________

README file for fates_params_api34_MLongo_TRYv1_2PFT_correctSLA_vcmax40.55.nc .
Early (PFT 1) and late (PFT 2) successional broadleaf evergreen trees for the South American tropics.

Works with this branch: https://github.com/jennykowalcz/fates/tree/jkowalcz-merge-test

Developed primarily by Jennifer Kowalczyk (jenniferkowalczyk@lbl.gov) and Marcos Longo (LBL).

Parameters not mentioned below have the default values from API 34.

####################
From Marcos Longo’s TRY+ trait data cluster analysis (08/2023 version):

fates_hydro_p50_node for stem
fates_hydro_pinot_node for leaf
fates_hydro_pitlp_node for leaf
fates_hydro_thetas_node for stem
fates_stoich_nitr for leaf
fates_stoich_phos for leaf
fates_allom_d2h1
fates_allom_d2h2
fates_allom_d2h3
fates_allom_la_per_sa_int **
fates_hydro_srl
fates_leaf_slatop
fates_turb_leaf_diameter
fates_wood_density

** additionally, an empirical correction was applied to these parameter values to bring modeled sapwood area into better agreement with observation 

######################
Derived using eco-transfer functions from Christoffersen et al. (2016):

fates_hydro_epsil_node for leaf and stem
fates_hydro_pinot_node for stem 
fates_hydro_pitlp_node for stem
fates_hydro_thetas_node for leaf

#####################
From other sources:

fates_alloc_storage_cushion — based on Signori-Müller et al. (2021)
fates_maintresp_leaf_vert_scaler_coeff2 — Jessica Needham
fates_recruit_seed_alloc_mature — Polly Thornton
fates_recruit_seed_dbh_repro_threshold — Polly Thornton
fates_recruit_seed_supplement  — early value from Puerta-Piñero et al (2013), late value set to be 1/2 early

######################
Parameter values chosen qualitatively to align with ecological expectations:

fates_mort_hf_sm_threshold — chose values from range suggested by Polly Thornton so that late is more drought resistant  than early 
fates_maintresp_reduction_curvature — set so that late PFT has conservative strategy, early has aggressive
fates_maintresp_reduction_intercept — as above
fates_mort_scalar_cstarvation — late PFT has lower rate of C-starvation mortality than early
fates_mort_scalar_hydrfailure — late PFT has lower rate of hydraulic failure mortality than early
fates_mort_upthresh_cstarvation
fates_nonhydro_smpsc 
fates_turnover_leaf — set to 1 year for for early and 3 years for late
fates_turnover_fnrt — set to equal fates_turnover_leaf
fates_turnover_leaf_ustory — set to equal 3 x fates_turnover_leaf
fates_mort_bmort — set to achieve realistic PFT lifespans

#####################
Parameters used for tuning:

fates_leaf_vcmax25top — tuned to achieve realistic LAI for tropics (~5 on average over Amazon ecoregion) while keeping vcmax early > vcmax late

###################
Parameters to select non-default model or solving method:
fates_allom_hmode = 2
fates_hydro_solver = 2
fates_maintresp_leaf_model = 2
fates_mort_cstarvation_model = 2

####################
References:
Christoffersen, B.O., Gloor, M., Fauset, S., Fyllas, N.M., Galbraith, D.R., Baker, T.R., Kruijt, B., Rowland, L., Fisher, R.A., Binks, O.J. and Sevanto, S., 2016. Linking hydraulic traits to tropical forest function in a size-structured and trait-driven model (TFS v. 1-Hydro). Geoscientific Model Development, 9, pp.4227-4255.

Puerta-Piñero, C., Muller-Landau, H.C., Calderón, O. and Wright, S.J., 2013. Seed arrival in tropical forest tree fall gaps. Ecology, 94, pp.1552-1562.

Signori-Müller, C., Oliveira, R.S., Barros, F.D.V., Tavares, J.V., Gilpin, M., Diniz, F.C., Zevallos, M.J.M., Yupayccana, C.A.S., Acosta, M., Bacca, J. and Chino, R.S.C., 2021. Non-structural carbohydrates mediate seasonal water stress across Amazon forests. Nature Communications, 12, p.2310.

