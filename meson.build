project('qmc5883p', 'c', 'cpp',
  default_options : [
    'buildtype=minsize',
    'b_lto=true',
    'cpp_rtti=false',
    'cpp_eh_=none',
    'c_std=gnu11',
    'cpp_std=gnu++11',
    'b_staticpic=false',
  ],
)

assert(meson.is_cross_build(), 'Arduino projects can only be built in a cross build environment.')

qmc5883p_inc_dir = [
  '.',
]

qmc5883p_lib = static_library(meson.project_name(),
  include_directories: qmc5883p_inc_dir,
  sources: [ 
    'qmc5883p.cpp',
  ],
  dependencies : [
    #subproject('arduinocore-avr').get_variable('arduinocore_dep'),
    #subproject('arduinocore-avr').get_variable('arduinocore_main_dep'),
    subproject('arduinocore-avr').get_variable('arduinocore_wire_dep'),
  ],
)

qmc5883p_dep = declare_dependency(
  link_with: qmc5883p_lib,
  include_directories: qmc5883p_inc_dir,
)
