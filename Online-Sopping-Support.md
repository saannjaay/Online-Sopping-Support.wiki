

Learn the concept of query String 

===========================================
Step 1
For this concept use annotation list

@Request param

@RequestMapping(value="/test")
	public ModelAndView test(@RequestParam(value="gretting")String gretting) {
	ModelAndView mv = new ModelAndView("page");
	mv.addObject("gretting" ,gretting);
	return mv;

use url
: http://localhost:8686/OnlineShoppingSupport/test 
this time you will get error 
HTTP Status 400 - Required String parameter 'gretting' is not present
now change url 
http://localhost:8686/OnlineShoppingSupport/test?gretting=welcome baba
you will get success
==============================================================
Step 2

// query String concept required=false no need to set value
	@RequestMapping(value = "/test")
	public ModelAndView test(@RequestParam(value = "gretting", required = false) String gretting) {
		
		if (gretting==null)
		{
			// if greating value not set by default 
			
			gretting="JAY MATA RANI";
		}

		ModelAndView mv = new ModelAndView("page");
		mv.addObject("gretting", gretting);

		return mv;


