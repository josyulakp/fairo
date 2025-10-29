clone original polymetis:
 `https://github.com/facebookresearch/polymetis`

edit: 
 `vim polymetis/polymetis/torch_isolation/include/torch_server_ops.hpp`
 ..
 #include\<cstddef\> //add line 
 ..
 
clone fairo 
 `https://github.com/facebookresearch/fairo/`

replace polymetis folder with the original polymetis folder 
`cp polymetis --> fairo/polymetis`

clone libfranka checkout 0.15.2 & build 
     `cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=/opt/openrobots/lib/cmake -DBUILD_TESTS=OFF ..`
   
paste into polymetis
	`polymetis/polymetis/src/clients/franka_panda_client/third_party/libfranka`

create env
     `conda env create -f ./polymetis/environment.yml`
   
install stuff 
```
     pip install -e ./polymetis
     pip install dash_core_components==2.0.0 dash_html_components==2.0.0 dash_table==5.0.0
     pip install --force-reinstall torch==1.13.1 --index-url https://download.pytorch.org/whl/cpu
     pip install protobuf==3.19.4
     cd ./polymetis/build
   
     cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_FRANKA=[OFF/ON] -DBUILD_TESTS=[OFF/ON] -DBUILD_DOCS=[OFF/ON]
     make -j
```
test  
     `launch_robot.py robot_client=franka_hardware`
     
 
update some deps 
```
     pipdeptree -r -p gdict
     pip uninstall -y gdict
     pip install --upgrade click>=8.0.3
     pip uninstall -y sphinx-book-theme
     pip install --upgrade click>=8.0.3
```
