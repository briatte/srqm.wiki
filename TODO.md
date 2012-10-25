week1, 59: sysuse lifeexp, clear
week1, 240: foreach p in catplot estout fre lookfor_all spineplot tabout
week3, 225: spineplot hh sq, name(spine_hh, replace) scheme(burd7)
week3, 257: spineplot city8 sq, name(sq_city3, replace) scheme(burd7)
week3, 287:

* Plot.
tw conn sq agegroup if city2==0 || ///
	rcap ul ll agegroup if city2==0 || ///
	rcap ul ll agegroup if city2==1 || ///
	conn sq agegroup if city2==1, ms(Oh) ///
	xlab(1 "16-33" 2 "34-49" 3 "50-64" 4 "65+") ///
	legend(subtitle("City population") pos(3) col(1) ///
	order(1 "< 500,000" 4 "> 500,000")) ///
	yti("Attitude = (status quo)") scheme(burd4) // that was long