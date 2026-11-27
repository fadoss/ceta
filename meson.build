project('ceta', 'cpp', version: 'alpha4')

sourceFiles = [
	'ceta/closure.cc',
	'ceta/counter_ac_explorer.cc',
	'ceta/lcounter_ac_explorer.cc',
	'ceta/ldsolver.cc',
	'ceta/membership.cc',
	'ceta/semilinear_ac_explorer.cc',
	'ceta/sls.cc',
	'ceta/subset_construction.cc',
	'ceta/ta.cc',
]

install_headers(
  'ceta/ceta.hh',
  'ceta/export.h',
  'ceta/membership.hh',
  'ceta/subset_construction.hh',
  'ceta/ta.hh',
)

#
## Build configuration

conf = configuration_data()
cpp = meson.get_compiler('cpp')

# Check for the ability to specify function visiblity
conf.set('HAVE_GCC_CLASS_VISIBILITY',
         cpp.has_function_attribute('visibility:default') and
         cpp.has_function_attribute('visibility:hidden'),
         description: 'if compiler supports visibility attributes')

configure_file(output: 'config.h', configuration: conf)

#
## Static and dynamic libraries

libceta = both_libraries('ceta', sourceFiles, gnu_symbol_visibility: 'internal', install: true)

#
# Tests (can be run with meson test)

tests = ['acparser', 'ceta', 'closure', 'earley', 'ld', 'learncfg',
         'matrix', 'membership', 'parikh', 'sls']

foreach name : tests
	test(name, executable(f'test@name@', f'tests/test@name@.cc',
	                      link_with: [libceta],
	                      include_directories: ['ceta'],
	                      build_by_default: false))
endforeach

#
## Documentation (with doxygen)

doxygen = find_program('doxygen', required: false)

if doxygen.found()
  # custom_target('docs', command: ['doxygen'], build_by_default: false)
endif

#
## Examples

examples = ['example1', 'example2', 'tester']

foreach name : examples
  executable(name, f'examples/@name@.cc',
	           link_with: [libceta],
	           include_directories: ['ceta'],
	           build_by_default: false)
endforeach
