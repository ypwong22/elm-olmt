{\rtf1\ansi\ansicpg1252\cocoartf2761
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;\f1\fswiss\fcharset0 Helvetica-Bold;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\margl1440\margr1440\vieww18820\viewh13160\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 README file for fates_params_api34_MLongo_TRYv1_2PFT_ebmort_hi_fmdf1_kmax.nc\
Early (PFT 1) and late (PFT 2) successional broadleaf neotropical evergreen trees.\
\
Works with this branch: https://github.com/jennykowalcz/fates/tree/jkowalcz-merge-test\
\
Parameters not mentioned below have the default values from API 34.\
\
####################\

\f1\b From Marcos Longo\'92s TRY+ trait data cluster analysis (08/2023 version):\

\f0\b0 \
fates_hydro_p50_node for stem\
fates_hydro_pinot_node for leaf\
fates_hydro_pitlp_node for leaf\
fates_hydro_thetas_node for stem\
fates_stoich_nitr for leaf\
fates_stoich_phos for leaf\
fates_allom_d2h1\
fates_allom_d2h2\
fates_allom_d2h3\
fates_allom_la_per_sa_int\
fates_hydro_srl\
fates_leaf_slatop\
fates_turb_leaf_diameter\
fates_wood_density\
\
######################\

\f1\b Derived using eco-transfer functions from Christoffersen et al. (2016):\

\f0\b0 \
fates_hydro_epsil_node for leaf and stem\
fates_hydro_pinot_node for stem \
fates_hydro_pitlp_node for stem\
fates_hydro_thetas_node for leaf\
\
#####################\

\f1\b From other sources:\
\

\f0\b0 fates_alloc_storage_cushion \'97 based on Signori-M\'fcller et al. (2021)\
fates_maintresp_leaf_vert_scaler_coeff2 \'97 Jessica Needham\
fates_recruit_seed_alloc_mature \'97 Polly Thornton\
fates_recruit_seed_dbh_repro_threshold \'97 Polly Thornton\
fates_recruit_seed_supplement  \'97 early value from Puerta-Pi\'f1ero et al (2013), late value set to be 1/2 early\
\
######################\

\f1\b Parameter values chosen qualitatively to align with ecological expectations:\

\f0\b0 \
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0
\cf0 fates_hydro_kmax_node \'97 late value kept at default, early set to 2 x late\
fates_mort_hf_sm_threshold \'97 chose values from range suggested by Polly Thornton so that late is more drought resistant  than early \
fates_maintresp_reduction_curvature \'97 set so that late PFT has conservative strategy, early has aggressive\
fates_maintresp_reduction_intercept \'97 as above\
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0
\cf0 fates_mort_scalar_cstarvation \'97 late PFT has lower rate of C-starvation mortality than early\
fates_mort_scalar_hydrfailure \'97 late PFT has lower rate of hydraulic failure mortality than early\
fates_mort_upthresh_cstarvation\
fates_nonhydro_smpsc \
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0
\cf0 fates_turnover_leaf \'97 set to 1 year for for early and 3 years for late\
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0
\cf0 fates_turnover_fnrt \'97 set to equal fates_turnover_leaf\
fates_turnover_leaf_ustory \'97 set to equal 3 x fates_turnover_leaf\
\
#####################\

\f1\b Parameters used for tuning:\

\f0\b0 \
fates_mort_bmort \'97 set to achieve realistic PFT lifespans\
fates_leaf_vcmax25top \'97 tuned to achieve better match of LAI, GPP, and AGB to ILAMB benchmarks\
\
###################\

\f1\b Parameters to select non-default model or solving method:\
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\b0 \cf0 fates_allom_hmode = 2\
fates_hydro_solver = 2\
fates_maintresp_leaf_model = 2\
fates_mort_cstarvation_model = 2\
\
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0
\cf0 ####################\

\f1\b References:\

\f0\b0 Christoffersen, B.O., Gloor, M., Fauset, S., Fyllas, N.M., Galbraith, D.R., Baker, T.R., Kruijt, B., Rowland, L., Fisher, R.A., Binks, O.J. and Sevanto, S., 2016. Linking hydraulic traits to tropical forest function in a size-structured and trait-driven model (TFS v. 1-Hydro). Geoscientific Model Development, 9, pp.4227-4255.
\f1\b \

\f0\b0 \
Puerta-Pi\'f1ero, C., Muller-Landau, H.C., Calder\'f3n, O. and Wright, S.J., 2013. Seed arrival in tropical forest tree fall gaps. Ecology, 94, pp.1552-1562.\
\
Signori-M\'fcller, C., Oliveira, R.S., Barros, F.D.V., Tavares, J.V., Gilpin, M., Diniz, F.C., Zevallos, M.J.M., Yupayccana, C.A.S., Acosta, M., Bacca, J. and Chino, R.S.C., 2021. Non-structural carbohydrates mediate seasonal water stress across Amazon forests. Nature Communications, 12, p.2310.\
\
}