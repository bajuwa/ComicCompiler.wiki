### To perform a release...

0. Merge all code to the relevant version branch    
0. Run all tests to confirm it still works (currently a manual process)    
    a. Consider adding new tests if major features were added    
0. Update all code locations where version numbers occur    
    a. setup.py (for pypi)
0. Generate new comgui.exe file    
    a. Requires auto-py-to-exe : https://pypi.org/project/auto-py-to-exe/    
    b. In terminal from ComicCompiler directory, run: `pyinstaller -y -F -w --add-data "comiccompiler";"comiccompiler/" -n comgui.exe "comgui-launcher.py"`    
    c. Test that the output `dist/comgui.exe` can run and then move it to the base repo directory, overriding the old one
0. Merge to master    
0. Tag master as the new version    
0. Recompile and push the PyPI dist    
    a. Commands to run from main ComicCompiler directory    
        i. `python setup.py sdist bdist_wheel`    
        ii. `python -m twine upload dist/*`    
    b. PyPI : https://pypi.org/project/comicom/     
    c. Guide : https://packaging.python.org/tutorials/packaging-projects/    
    d. Note: Need to do this from terminal and not windows gitbash due to bug in twine and/or pypi    
0. Verify all documentation is still accurate; Use this for TOC: https://magnetikonline.github.io/markdown-toc-generate/    
    a. Installation steps    
    b. Command line arguments    
    c. FAQ / Tutorials    
0. [Optional] Create a new minor version branch    