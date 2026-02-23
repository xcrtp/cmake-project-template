macro(add_xc_file_test NAME)
    xc_add_test(${NAME} ${NAME}.cc PRIVATE_LINK ${ARGN})
endmacro(add_xc_file_test)

add_xc_file_test(hello)

