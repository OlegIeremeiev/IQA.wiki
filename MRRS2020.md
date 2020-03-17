# List of full-reference IQA
This page contains references to all used in MRRS-2020 conference paper "Improved robust linearized full-reference 
combined metric for remote sensing" full-reference metrics

## Metrics
- [MeTriX MuX Visual Quality Assessment Package for MATLAB](http://ollie-imac.cs.northwestern.edu/~ollie/GMM/code/metrix_mux/)
   - PSNR
   - MSE
   - WSNR, "T. Mitsa, K.L. Varkur, Evaluation of contrast sensitivity functions for the formulation of quality measures incorporated in halftoning algorithms, in:  IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), Minneapolis, USA, 1993, pp. 301-304".
   - NQM, "Damera-Venkata N., Kite T., Geisler W., Evans B. and Bovik A., Image Quality Assessment Based on a Degradation Model, IEEE Transactions on Image Processing, Vol. 9, 2000, pp. 636-650".
   - UQI, "Wang Z., Bovik A., A universal image quality index, IEEE Signal Processing Letters, vol. 9, March, 2002, pp. 81-84".
   - SSIM, "Wang Z., Bovik A., Sheikh H., Simoncelli E., Image quality assessment: from error visibility to structural similarity, IEEE Transactions on Image Processing, vol.13, 2004, pp.600-612".
   - MSSIM, "Z. Wang, E.P. Simoncelli, and A. C. Bovik, "Multi-scale structural similarity for image quality assessment", IEEE Asilomar Conf. Signals, Systems, and Computers, pp. 1398-1402, 2003".
   - IFC, "H. R. Sheikh, A. C. Bovik, and G. de Veciana, "An Information Fidelity Criterion for Image  Quality Assessment Using Natural Scene Statistics," IEEE Transactios on Image Processing, in publication, May 2005".
   - VIF and VIFP, "Sheikh H. R. and Bovik A. C., Image Information and Visual Quality, IEEE Transactions on Image Processing, vol. 15, February, 2006, pp. 430-444".
- DCTUNE, "Solomon J. A., Watson A. B., and Ahumada A., Visibility of DCT basis functions: Effects of contrast masking, Proceedings of Data Compression Conference, 1994, pp. 361-370".
- MSVD, "Aleksandr Shnayderman, Alexander Gusev, and Ahmet M. Eskicioglu, "An SVD-Based Grayscale Image Quality Measure for Local and Global Assessment", IEEE TRANSACTIONS ON IMAGE PROCESSING, VOL. 15, NO. 2, FEBRUARY 2006".
- QILV, ""



			%.
			configure.MSVD={'MSVD',	'@(x,y,z) SVDQualityMeasure(x,y,z)',	[path,'M-SVD',filesep],'Color','color','InputType','args','Input',{8},'Output','second'};
			% S. Aja-Fern?ndez, R. San Jos? Est?par, C. Alberola-L?pez and C.F. Westin, "Image quality assessment based on local variance", EMBC 2006,  New York, Sept. 2006.
			configure.QILV={'QILV',	'@(x,y,z) qilv(x,y,z)',	[path,'QILV',filesep],'Color','gray','InputType','args','Input',{0}};
			% VSNR: A Wavelet-Based Visual Signal-to-Noise Ratio for Natural Images," D. M. Chandler and S. S. Hemami, published in the IEEE Transactions on Image Processing, September 2007. 
			configure.VSNR={'VSNR',		'@(x,y,z) metrix_mux(x,y,z)',[path,'metrix_mux',filesep], 'Color','gray','InputType','name','Input',{'VSNR'}};
			% Egiazarian K., Astola J., Ponomarenko N., Lukin V., Battisti F., Carli M. New full-reference quality metrics based on HVS, Proceedings of the Second International Workshop on Video Processing and Quality Metrics, Scottsdale, USA, 2006, 4 p
			configure.PSNRHVS={	'PSNRHVS',	'@(x,y) psnrhvsm_s_mex(x,y)',	[path,'PSNRHVSM',filesep],'Color','gray','Output','second'};
			% N. Ponomarenko, F. Silvestri, K.Egiazarian, M. Carli, V. Lukin, On Between-Coefficient Contrast Masking of DCT Basis Functions, Proceedings of Third International Workshop on Video Processing and Quality Metrics for Consumer Electronics VPQM-07, January, 2007, 4p
			configure.PSNRHVSM={'PSNRHVSM',	'@(x,y) psnrhvsm_s_mex(x,y)',	[path,'PSNRHVSM',filesep],'Color','gray'};
			% Mehul P. Sampat, Zhou Wang, Shalini Gupta, Alan Conrad Bovik, Mia K. Markey, Complex Wavelet Structural Similarity: A New Image Similarity Index, IEEE TRANSACTIONS ON IMAGE PROCESSING, VOL. 18, NO. 11, NOVEMBER 2009
			configure.CWSSIM={'CWSSIM',	'@(x,y,z,z1,z2,z3) cwssim_index(x,y,z,z1,z2,z3)',	[path,'CWSSIM',filesep], 'Color','gray','InputType','args','Input',{6,16,0,0}};
			% E.C. Larson, D.M. Chandler, Most apparent distortion: full-reference image quality assessment and the role of strategy, ELECTIM, 19 (2010) 011006-011006-011021.
% 			configure.MAD_INDEX={'MAD_INDEX',	'@(x,y) MAD_index(x,y)',	[path,'MAD_index',filesep],'System','windows'};
			% Lin Zhang, Lei Zhang, and Xuanqin Mou, "RFSIM: a feature based image quality assessment metric using Riesz transforms", in: Proc. IEEE International Conference on Image Processing, 2010, Hong Kong.
			configure.RFSIM={'RFSIM',	'@(x,y) RFSIM(x,y)',	[path,'RFSIM',filesep],'Color','gray'};
			
			% 2011
			% N. Ponomarenko, O. Ieremeiev, V. Lukin, K. Egiazarian, M. Carli, Modified Image Visual Quality Metrics for Contrast Change and Mean Shift Accounting, Proceedings of CADSM, February 2011, Ukraine, pp. 305 - 311.
			configure.PSNRHAy={	'PSNRHAy',	'@(x,y) psnrhma_s2(x,y)',		[path,'PSNRHMA',filesep],	'Color','gray','Output','second'};
			configure.PSNRHMAy={'PSNRHMAy',	'@(x,y) psnrhma_s2(x,y)',		[path,'PSNRHMA',filesep],	'Color','gray'};
			configure.PSNRHA={	'PSNRHA',		'@(x,y) color_psnrhma(x,y)',	[path,'PSNRHMA',filesep],	'Output','second'};
			configure.PSNRHMA={	'PSNRHMA',	'@(x,y) color_psnrhma(x,y)',	[path,'PSNRHMA',filesep]};
			% N. Ponomarenko, L. Jin, V. Lukin, K. Egiazarian, Self-Similarity Measure for Assessment of Image Visual Quality, in: J. Blanc-Talon, R. Kleihorst, W. Philips, D. Popescu, P. Scheunders (Eds.) Advanced Concepts for Intelligent Vision Systems, Springer Berlin Heidelberg, 2011, pp. 459-470.
% 			configure.MSDDM={'MSDDM',	'@(x,y) msddm(x,y)',	[path,'MSDDM',filesep],'Color','custom','System','windows'};
			% L. Zhang, L. Zhang, X. Mou, and D. Zhang, "FSIM: a feature similarity index for image quality assessment, " IEEE Trans. Image Process., vol. 20, no. 5, pp. 2378-2386, 2011.
			configure.FSIM={'FSIM',	'@(x,y) FeatureSIM(x,y)',	[path,'FSIM',filesep],'Color','gray'};
			configure.FSIMc={'FSIMc',	'@(x,y) FeatureSIM(x,y)',	[path,'FSIM',filesep],'Output','second'};
			% Z. Wang, Q. Li, Information Content Weighting for Perceptual Image Quality Assessment, IEEE Transactions on Image Processing, 20 (2011) 1185-1198.
			configure.IWSSIM={'IWSSIM',	'@(x,y) iwssim(x,y)',	[path,'IWSSIM_IWPSNR',filesep],'Color','gray'};
% 			configure.IWPSNR={'IWPSNR',	'@(x,y) iwssim(x,y)',	[path,'IWSSIM_IWPSNR',filesep],'Color','gray','Output','third'};
			% Songnan Li, Fan Zhang, Lin Ma, King Ngi Ngan, "Image quality assessment by separately evaluating detail losses and additive impairments", IEEE Transactions on Multimedia, Vol. 13, no. 5, pp. 935-949, Oct. 2011.
			configure.ADM={'ADM',	'@(x,y) ADM(x,y)',	[path,'ADM',filesep],'Color','gray'};
			
			%2012
			% A. Liu, W. Lin, and M. Narwaria, "Image quality assessment based on gradient similarity," IEEE Trans. Image Process., vol. 21, no. 4, pp. 1500-1512, 2012.
			configure.GSM={'GSM',	'@(x,y) GSM(x,y)',	[path,'GSM',filesep],'Color','color'};
			% J. Wu, W. Lin, G. Shi, A. Liu, Perceptual Quality Metric with Internal Generative Mechanism, IEEE Trans. on Image Processing, 2012.
			configure.IGM={'IGM',		'@(x,y) func_igm_iqa_metric(x,y)',	[path,'IGM',filesep],'Color','gray'};
			% L. Zhang, H. Li, SR-SIM: A fast and high performance IQA index based on spectral residual, in:  19th IEEE International Conference on Image Processing (ICIP), Orlando, USA, 2012, pp. 1473-1476.
			configure.SRSIM={'SRSIM',	'@(x,y) SR_SIM(x,y)',	[path,'SRSIM',filesep]};
			
			% 2013
			% H.-W. Chang, H. Yang, Y. Gan, and M.-H. Wang, "Sparse Feature Fidelity for Perceptual Image Quality Assessment," IEEE Trans. Image Process., vol. 22, no. 10, pp. 4007-4018, Oct. 2013.
			configure.SFF={'SFF',	'@(x,y,z) SFF(x,y,z)',	[path,'SFF',filesep], 'PreprocType','load','Preprocessing','W.mat','InputType','variable','Input',{'W'} };
			% Wufeng Xue, Lei Zhang, Xuanqin Mou, and Alan C. Bovik, "Gradient Magnitude Similarity Deviation: A Highly Efficient Perceptual Image Quality Index", IEEE Transactions on Image Processing Volume: 23 Issue: 2, 2013 
			configure.GMSD={'GMSD',	'@(x,y) GMSD(x,y)',	[path,'GMSD',filesep],'Color','gray'};
			% Zhang, X., Feng, X., Wang, W., & Xue, W. (2013). Edge strength similarity for image quality assessment. IEEE Signal processing letters, 20(4), 319-322.
			configure.ESSIM={'ESSIM',	'@(x,y) ESSIM(x,y)',	[path,'ESSIM',filesep],'Color','color'};
			% Reenu, M. ; David, Dayana ; Raj, S.S.Aneesh ; Nair, Madhu S. , "Wavelet Based Sharp Features (WASH): An Image Quality Assessment Metric Based on HVS", 2nd International Conference on Advanced Computing, Networking and Security (ADCONS), 2013, pp.79-83, December 2013.
			configure.WASH={'WASH',	'@(x,y,z1,z2,z3) WASH_IQA_METRIC(x,y,z1,z2,z3)',	[path,'WASH',filesep], 'Color','gray','InputType','args','Input',{0.2,2,1}};
			
			%2014
			%Lin Zhang et al., "VSI: A Visual Saliency Induced Index for Perceptual Image Quality Assessment", IEEE TRANSACTIONS ON IMAGE PROCESSING, VOL. 23, NO. 10, OCTOBER 2014
			configure.VSI={'VSI',	'@(x,y) VSI(x,y)',	[path,'VSI',filesep]};
			% E. Dumic, S. Grgic, M. Grgic "IQM2: new image quality measure based on steerable pyramid wavelet transform and structural similarity index" Signal, Image and Video Processing, September 2014, Volume 8, Issue 6, pp 1159�1168
			configure.IQM2={'IQM2',	'@(x,y) iqm_measure(x,y)',	[path,'IQM2',filesep],'Color','gray'};

			%2015
			% Balanov, A., Schwartz, A., Moshe, Y., & Peleg, N. (2015, September). Image quality assessment based on DCT subband similarity. In Image Processing (ICIP), 2015 IEEE International Conference on (pp. 2105-2109)
			configure.DSS={'DSS',	'@(x,y) dss_index(x,y)',	[path,'DSS',filesep],'Color','gray'};
			% Hua-wen Chang, Qiu-wen Zhang, Qing-gang Wu, and Yong ME = MetricEval;Gan,"Perceptual image quality assessment by independent feature detector", Neurocomputing, vol. 151, pp. 1142-1152, March 2015
%			configure.IFS={'IFS',	'@(x,y,z) IFS(x,y,z)',	[path,'IFS',filesep], 'PreprocType','load','Preprocessing','iW.mat','InputType','variable','Input',{'iW'} };
			% Zhou, Fei, et al. �Image Quality Assessment Based on Inter-Patch and Intra-Patch Similarity.� {PLOS} {ONE}, edited by Ke Lu, vol. 10, no. 3, Public Library of Science ({PLoS}), Mar. 2015, p. e0116312, doi:10.1371/journal.pone.0116312.
			% Akshay Gore (2019). Image Quality Assessment Based on InterPatch and Intra-Patch (https://www.mathworks.com/matlabcentral/fileexchange/54569-image-quality-assessment-based-on-interpatch-and-intra-patch), MATLAB Central File Exchange. Retrieved March 25, 2019.
% 			configure.IISI={'IISI',	'@(x,y,z) ourIQA(x,y,z)',	[path,'IISI',filesep], 'Color','gray','InputType','name','Input',{'both'}};
			
			%2016
			% Please cite the paper (K. Gu, S. Wang, G. Zhai, W. Lin, X. Yang, and  W. Zhang, "Analysis of distortion distribution for pooling in image  quality prediction," IEEE Trans. Broadcasting, 2016.)
			configure.ADD_GSIM={'ADD_GSIM',	'@(x,y,z) ADD(x,y,z)',	[path,'ADD',filesep], 'Color','gray','InputType','name','Input',{'GSIM'}};
			configure.ADD_SSIM={'ADD_SSIM',	'@(x,y,z) ADD(x,y,z)',	[path,'ADD',filesep], 'Color','gray','InputType','name','Input',{'SSIM'}};
			% Tonghan Wang, Lu Zhang, Huizhen Jia, Baosheng Li and Huazhong Shu, "Multiscale contrast similarity deviation: an effective and efficient index for perceptual image quality assessment",  Signal Processing: Image Communication, Elsevier, 2016, 45, pp.1�9
			configure.MCSD={'MCSD',	'@(x,y) mcsd(x,y)',	[path,'MCSD',filesep],'Color','gray'};
			% Hossein Ziaei Nafchi, Atena Shahkolaei, Rachid Hedjam and Mohamed Cheriet, "Mean Deviation Similarity Index: Efficient and Reliable Full-Reference Image Quality Evaluator", IEEE Access, vol. 4, pp. 5579-5590, 2016.
			configure.MDSI={'MDSI',	'@(x,y) MDSI(x,y)',	[path,'MDSI',filesep],'Color','color'};
			% D. Temel, M. Prabhushankar, and G. AlRegib, ?UNIQUE: Unsupervised Image Quality Estimation, in IEEE Signal Processing Letters, vol.23, no.10, pp.1414-1418, October 2016
			configure.UNIQUE={'UNIQUE',	'@(x,y) mslUNIQUE(x,y)',	[path,'UNIQUE',filesep],'Color','color'};
			configure.MSUNIQUE={'MSUNIQUE',	'@(x,y) mslMSUNIQUE(x,y)',	[path,'MS-UNIQUE',filesep],'Color','color'};
			
			%2017
			% K. Gu, L. Li, H. Lu, X. Min, and W. Lin, "A fast reliable image quality predictor by fusing micro- and macro-structures," IEEE Trans. Ind. Electron., vol. 64, no. 5, pp. 3903-3912, 2017.
			configure.PSIM={'PSIM',	'@(x,y) PSIM(x,y)',	[path,'PSIM',filesep],'Color','color'};
			% Jia, Huizhen and Tonghan Wang. "Contrast and visual saliency similarity induced index for image quality assessment", Computer Vision and Pattern Recognition, 2017
			configure.CVSSI={'CVSSI',	'@(x,y) vspluscontrast(x,y)',	[path,'CVSSI',filesep],'Color','gray'};
			% Oleg Ieremeiev, Vladimir Lukin, Nikolay Ponomarenko, Karen Egiazarian, Full-reference metrics multidistortional analysis, Image Processing: Algorithms and Systems XV, Pages	27-35, 2017
			configure.PSNRHMA_mod={	'PSNRHMA_mod',	'@(x,y) new_psnrhmac(x,y)',	[path,'PSNRHMA_mod',filesep]};
			% Egiazarian, K.O., Ponomarenko, M., Lukin, V.V., & Ieremeiev, O. (2017). Statistical evaluation of visual quality metrics for image denoising.
			configure.DSI={'DSI',	'@(x,y) dsi(x,y)',	[path,'DSI',filesep],'Color','gray'};

			%2018
			% M. Ponomarenko, K. Egiazarian, V. Lukin, V. Abramova, "Structural Similarity Index with Predictability of Image Blocks", in Proceedings of International Conference MMET 2018, July 2-5, 2018, 4p. 
			configure.CSSIM={'CSSIM',	'@(x,y) cssim(x,y)',	[path,'CSSIM',filesep],'Color','color'};
			configure.CSSIM4={'CSSIM4',	'@(x,y) cssim4(x,y)',	[path,'CSSIM4',filesep],'Color','color'};
			configure.SSIM4={'SSIM4',	'@(x,y) ssim4(x,y)',	[path,'SSIM4',filesep],'Color','gray'};
			%Rafael Reisenhofer, Sebastian Bosse, Gitta Kutyniok, Thomas Wiegand, A Haar Wavelet-Based Perceptual Similarity Index for Image Quality Assessment, Signal Processing: Image Communication Volume 61, February 2018, Pages 33-43.
			configure.HaarPSI={'HaarPSI',	'@(x,y) HaarPSI(x,y)',	[path,'HaarPSI',filesep]};%,'InputType','args','Input',{0}};
			% Yang G, Li D, Lu F, et al. RVSIM: a feature similarity method for full-reference image quality assessment[J]. EURASIP Journal on Image and Video Processing, 2018
			configure.RVSIM={'RVSIM',	'@(x,y) RVSIM(x,y)',	[path,'RVSIM',filesep],'Color','gray'};
