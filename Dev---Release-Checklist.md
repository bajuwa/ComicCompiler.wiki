### To perform a release...

0. Merge all code to the relevant version branch    
0. Run all tests to confirm it still works (currently a manual process)    
    1. Consider adding new tests if major features were added    
0. Update all code locations where version numbers occur    
    1. setup.py (for pypi)
0. Generate new comgui.exe file    
    1. Requires auto-py-to-exe : https://pypi.org/project/auto-py-to-exe/    
    1. In terminal from ComicCompiler directory, run: `pyinstaller -y -F -w --icon=pow_icon.ico --hidden-import pkg_resources.py2_warn --add-data "comiccompiler";"comiccompiler/" -n comgui.exe "comgui-launcher.py"`    
    1. Test that the output `dist/comgui.exe` can run and then move it to the base repo directory, overriding the old one
0. Merge to master    
0. Tag master as the new version    
0. Recompile and push the PyPI dist    
    1. Commands to run from main ComicCompiler directory    
        1. `python setup.py sdist bdist_wheel`    
        1. `python -m twine upload dist/*`    
    1. PyPI : https://pypi.org/project/comicom/     
    1. Guide : https://packaging.python.org/tutorials/packaging-projects/    
    1. Note: Need to do this from terminal and not windows gitbash due to bug in twine and/or pypi    
0. Verify all documentation is still accurate; Use this for TOC: https://magnetikonline.github.io/markdown-toc-generate/    
    1. Installation steps    
    1. Command line arguments    
    1. FAQ / Tutorials    
0. [Optional] Create a new minor version branch    