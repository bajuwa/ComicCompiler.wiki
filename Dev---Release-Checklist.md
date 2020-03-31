### To perform a release...

0. Merge all code to the relevant version branch    
1. Run all tests to confirm it still works (currently a manual process)    
    a. Consider adding new tests if major features were added    
2. Verify all documentation is still accurate    
    a. Installation steps    
    b. Command line arguments    
    c. FAQ / Tutorials    
2. Recompile and push the PyPI dist    
    a. https://dzone.com/articles/executable-package-pip-install     
3. Merge to master    
4. Tag master as the new version    
5. Create a new version branch    