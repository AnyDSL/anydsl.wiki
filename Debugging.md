This page provides some tips how to debug Impala/Thorin.

* change log level during debugging
    ```gdb
    call thorin::Log::set_min_level(0)
    ```
* Note that you can output thorin code during debugging:
    ```gdb
    call scope.thorin()
    call scope.write_thorin("my_file_scope.thorin")
    
    call world.thorin()
    call scope.write_thorin("my_file_world.thorin")
    ```
