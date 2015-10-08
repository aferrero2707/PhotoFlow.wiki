[PhotoFlow Wiki](https://github.com/aferrero2707/PhotoFlow/wiki) > [User Manual](https://github.com/aferrero2707/PhotoFlow/wiki/Photoflow-User-Manual) > User Interface Overview

The graphical user interface of photoflow is divided into three main panels:

1. the left panel, where the tree-like layers structure of the current image is shown
2. the image preview area
3. the right panel, which groups the GUI controlsa

![GUI layout](https://lh3.googleusercontent.com/kpxUKYv0j6iB2mw9GEq4qRr2o-Jfv-olZ7pEyS16851jiTavWyKUzWVa7QyPyjiGLt78lkKl8OL1vfr9b-F_mkQ82rAoYzKeg1XfpPXV7sgRuBM6xRG5smUYPZY2bgyfAV1oOhsyJ8Tv0DBo5w_2lmmehsiQok_Q9HMrznO09Mg90dUi3IOb4_mbMGj4_Ch8RZxQVysQzP07OSQXqCN2E-sbPPsAGej8FjZMDY8EIJqO-3P7iYETLexfWuHlLS4XW7Wt4g1ErhA85xuRUq-ijs9VufjlGSOy5gamaotVqFc4jvJzH7ivFbpb6gGhMMX3twWfL2rYTPAebnworKAPvYzScu7zG8ujV7DEZke64PwM46mXY18F_-Wpl1Ps-xUKx0nssmv5Mu3pOgHMfL4Xswbg4tw6wibss2qlOWkvfTTruyPTYfo7U9FjPktchv0VewSUdWZf44Y1Os4LmoJUyGzn5kZxbILyvDKWtumPBeomgUolp_ZV8lxZTz0BzUSyjHCubwJ0Q1mEzwSUxjij3FOelPKUKAfL6BJzUdotCDU=w1832-h1117-no)

The controls widgets that appear in the right panel have a common "header" followed by tool-specific widgets (sliders, curves, selectors, etc...):
![tools header](http://3.bp.blogspot.com/-j6eVNqv-f88/VddHlOLTc4I/AAAAAAAABR4/ci6fMRBiH4c/s1600/Screen%2BShot%2B2015-08-21%2Bat%2B17.44.38.png)

The common header includes the basic layer parameters (name, blend mode, opacity and intensity), plus a number of small buttons:


|   |   |
|---|---|
| <img align=left src=http://2.bp.blogspot.com/-cGd3wBSA51s/VdOnqqpWpII/AAAAAAAAAdY/wYvfAGwNXs4/s1600/collapse_doc.png height="48" width="48"> | Expand/collapse the controls.|
| <img align=left src=http://1.bp.blogspot.com/-EbEhXiOv9D8/VddoS_j1CxI/AAAAAAAABSI/8_0veHPLeZs/s1600/close_doc.png height="48" width="48"> | Close the controls (it does no remove/delete the corresponding layer). |
| <img align=left src="http://3.bp.blogspot.com/-8Nj4OKOPybY/VdOnxSOC-mI/AAAAAAAAAdk/pTAps_quF3w/s1600/visible_doc.png" height="48" width="48"> | Toggle the layer  visibility. This button has the same effect as the corresponding check box in the layers list. Both can be used simultaneously. |
| <img align=left src="http://4.bp.blogspot.com/-oGlcLNNU6A0/VdOnxU6p2TI/AAAAAAAAAdg/cncmxMuuaNc/s1600/mask_doc.png" height="48" width="48"> | Enable/disable the layer masks. When disabled, any grayscale layer mask associated to the layer is completely ignored. Useful to quickly preview the effect of a mask by toggling it on and off. |
| img align=left src="http://4.bp.blogspot.com/-fvNp49gP1EM/VdOnxQz6lEI/AAAAAAAAAds/OAWt8sqw41M/s1600/pushpin_doc.png" height="48" width="48"> | Toggle "sticky" flag on/off. When enabled, the preview area will always show the output of the corresponding layer, otherwise the composite output will be shown. Only one tool at a time will be set in "sticky" mode. |
| img align=left src="http://3.bp.blogspot.com/-OEBILvcpIq4/VdOn6wF3I0I/AAAAAAAAAd4/DSb_ghTgIOU/s1600/edit_doc.png" height="48" width="48"> | Toggle "editing" flag on/off. When enabled, mouse interactions in the preview area are allowed for the corresponding tool. Only one tool at a time will be set in "editing" mode. |

The rest of the controls are basically equivalent to the ones available in the previous tools dialogs. 

The "editing" flag probably deserves some additional clarifications. In PhotoFlow, several tools can be controlled via mouse interactions in the preview area. For example, control points can be added into a curves adjustment by control-clicking in the preview area, or the area selected by the crop tool can be adjusted by dragging the sides of a corresponding highlighted rectangle rendered on top of the preview image.
However, only one tool at a time can eventually interact with the preview area, otherwise it would be a complete anarchy. The "editing flag" toggle button serves exactly this purpose: it defines which tool takes exclusive control of the mouse interactions in the preview area.