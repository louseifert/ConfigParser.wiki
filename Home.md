### # ConfigParser is a handful of classes designed to make parsing configuration files and command line arguments straight forward presenting a consistent interface with a few security controls to the programmer.

https://louseifert.github.io/ConfigParser/

test_parser.cpp has the following test coverage.
## ConfigParser simplified usage:
	 
	int main(int c, char **arg) {
  		ConfigParser *config = new ConfigParser(c, arg);
		string variable=config->get_string("cmdSetting");
		std::cout << "the command line option -cmdSetting= was set to:" << variable << std::endl;
	        config->load_ini("path/to/ini");
		delete(config);
		return 0;
	}
	

	#Ini file format comments start with ; or #
	   #Leading white space is ignored
	[SectionHead]
	varaible1="someVariable"
	#accessible by SectionHead.variable1 a single set of quotes removed.
	flag_switch
	#has no equals/assignment operator, use config->has_flag("flag_switch");
	#flags have no section, a section head overrides the previous section head

	#The clp flags for the same thing woutd be -flag_switch -SectionHead.variable1=value
### [Documentation](https://louseifert.github.io/ConfigParser/)
------------------------------------------------------------------------------
                           GCC Code Coverage Report
Directory: .
------------------------------------------------------------------------------
File                                       Lines    Exec  Cover   Missing
------------------------------------------------------------------------------
include/ConfigParser.hpp                     163     159    97%   44,125,414,493
include/ParserExceptions.hpp                  11      11   100%
test_parser.cpp                              196     170    86%   46-48,64-65,97-99,109-110,123-126,130-132,169-171,185-187,233-235
------------------------------------------------------------------------------
TOTAL                                        370     340    91%
------------------------------------------------------------------------------
