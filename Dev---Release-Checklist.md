### To perform a release...

0. Merge all code to the relevant version branch    
1. Run all tests to confirm it still works (currently a manual process)    
    a. Consider adding new tests if major features were added    
2. Update all code locations where version numbers occur    
    a. setup.py (for pypi)
2. Merge to master    
4. Tag master as the new version    
3. Verify all documentation is still accurate    
    a. Installation steps    
    b. Command line arguments    
    c. FAQ / Tutorials    
5. [Optional] Create a new minor version branch    
6. Recompile and push the PyPI dist: https://pypi.org/manage/project/comic-compiler/release/    
    a. Guide: https://packaging.python.org/tutorials/packaging-projects/    
    b. Note: Need to do this from terminal and not windows gitbash due to bug in twine and/or pypi    