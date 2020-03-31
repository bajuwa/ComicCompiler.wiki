### To perform a release...

0. Merge all code to the relevant version branch    
0. Run all tests to confirm it still works (currently a manual process)    
    a. Consider adding new tests if major features were added    
0. Update all code locations where version numbers occur    
    a. setup.py (for pypi)
0. Generate new comgui.exe file    
    a. Requires auto-py-to-exe : https://pypi.org/project/auto-py-to-exe/    
    a. In terminal from ComicCompiler directory, run: `pyinstaller -y -F -w --add-data "modules";"modules/" -n comgui.exe "comgui-launcher.py"`
0. Merge to master    
0. Tag master as the new version    
0. Verify all documentation is still accurate    
    a. Installation steps    
    b. Command line arguments    
    c. FAQ / Tutorials    
0. Recompile and push the PyPI dist: https://pypi.org/manage/project/comic-compiler/release/    
    a. Guide: https://packaging.python.org/tutorials/packaging-projects/    
    b. Note: Need to do this from terminal and not windows gitbash due to bug in twine and/or pypi    
0. [Optional] Create a new minor version branch    