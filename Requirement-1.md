# Requirement  

**Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.**

# Test:

[Video Showing This Test](https://drive.google.com/file/d/1AkquE1nRdZhSO42pZvnYzWsv9HKtiDXc/view)  _(Shown at 4:20)_  
  
_Not shown in the video: using AD services as well. This was done by turning off **dc1** and using **mgmt1** to add a new domain user (Joe Eastman) and logging into that account on **wks1** while the **dc1** was still off._