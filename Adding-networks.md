1. Fork the [dl4mic-project](https://github.com/MontpellierRessourcesImagerie/dl4mic).
2. Clone the code of your forked repository.

![cloned-repository](http://dev.mri.cnrs.fr/attachments/download/2265/cloned.png)

3. In the folder ``dl4mic/networks`` add a folder with the name of your network.

![my-network-folder](http://dev.mri.cnrs.fr/attachments/download/2267/with_my_network.png)

4. You need two python-scripts in the newly created folder: ``train.py`` and ``predict.py``. A third script evaluate.py can be provided to run an evaluation of the trained network.

![scripts](http://dev.mri.cnrs.fr/attachments/download/2269/scripts.png)

5. Add three yml-files ``train.ylm``, ``predict.yml`` and ``evaluate.yml`` defining and describing the options of each script. These files will define the command-line options of the python scripts and they will be read by ImageJ. ImageJ will use them to create a parameter-dialog and pass the values to the python scripts.

![yml-files](http://dev.mri.cnrs.fr/attachments/download/2268/yml.png)

6. In your scripts use ```parser = ParserCreator.createArgumentParser("./evaluate.yml")``` to create a parser from the corresponding yml-file and use the parser to parse the command line options ```args = parser.parse_args(argv[1:])```

7. Pass the option values on to your network and run the training, prediction or evaluation.

8. When finished the script must output a marker, so that ImageJ will know that it finished. Use ```print("---training done---")```, ```print("---evaluation done---")``` or ```print("---prediction done---")``` in the corresponding scripts.

9. Put a html file named ```info.html``` about your network into the folder of the network. It can use an image named ```picture.png``` from the same folder. This file will be displayed when the user presses the info-button in ImageJ.

![info-html](http://dev.mri.cnrs.fr/attachments/download/2266/with_info.png)

10. Test and when everything works, push everything to your forked git-hub repository and make a pull-request.