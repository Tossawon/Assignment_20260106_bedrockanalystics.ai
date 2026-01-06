<!-- ABOUT THE PROJECT -->
## Technical assignment
The purpose of this assignment is to assess AWS LANDSAT8 image to download band 2, band 3,band 4. Then generate a true color image and map the road network of San Francisco city overlayed on top of the true-color image.
### Built With

This section is a list of major libraries used to bootstrap this project.
* anaconda
* [awscli](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html): version 1.2.10
* gdal: version  3.4.1
* rasterio: version 1.2.10
* geopandas: Version 0.10.2
* matplotlib_scalebar: Version0.8.0



<p align="right">(<a href="#top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Getting Started

This is assignment setting up your project locally.
To get a local copy up and running follow these simple example steps.

### Prerequisites

Checks the machine for Sitecore Container compatibility.

* Docker 

### Installation

Below is an instruct on setting and running up the docker.

1. Clone the repo
   ```sh
   git clone https://github.com/your_username_/Project-Name.git
   ```
2. build an image file for running the assignment
   ```sh
   docker build -t <name>:<tag> .
   ```
3. Start the container by the image file that is built from step 2 
   ```sh
   docker run -t -i --name <name_container> <name>:<tag> /bin/bash
   ```

<p align="right">(<a href="#top">back to top</a>)</p>



<!-- AWS CLI Configuration -->
## AWS CLI Configuration
Before runing this software, the aws cli need to be configured.

   ```sh
   $ aws configure
   ```
After runing `aws configure` you have to provide AWS Access Key ID and  AWS Secret. As following example below.
   ```ps
   AWS Access Key ID [****************I75X]: 
   AWS Secret Access Key [****************qx66]:
   Default region name [eu-central-1]:
   Default output format [csv]:
   ```
<p align="right">(<a href="#top">back to top</a>)</p>


<!-- USAGE EXAMPLES -->
## Example usage
This software is still quite basic, you may run using command like this.

* Generate true-color image and overlayed road network map of San Francisco city.
```py
   python solution.py -dst 'your output directory'
   ```
which will generate  `a recent scene for all landsat8 dataset on aws` of a true color image and road network overlayed on top of the true-color map. 
   ```py
      python solution.py -dst 'output directory (str)' -y 2019
   ```
which will generate  `a recent scene of the provided year` of a true color image and the road network map.
   ```py
      python solution.py -dst 'output directory (str)' -cld 10.00
   ```
which will generate `a recent cloudless scene which less than 10%` of a true color image and the road network map.
   ```py
      python solution.py -dst 'your output directory (str)' 
      -cld 10.00 -y 2021
   ```
which will generate `the most cloudless scene which less than 10% of the provided year` of a true color image and the road network map.

* Generate true-color image and overlayed road network map of other cities. Changing more extra parameters are required.
```py
   python solution.py -dst 'output directory (str)' -lat float -lon float -cityname 'Cityname' -xmin int -xmax int -ymin int -ymax int -mapname 'map.jpg '-rgbname 'truecolor.jpg' -wrsurl 'wrs shapefile of landsat8 pathrow url' -roadurl 'road network shapefile url' -ls8list 'aws ls8 scene list url' 
   ``` 
   which xmin,xmax,ymin and ymax need to be UTM coordinate for road network mapping.  



<p align="right">(<a href="#top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Tests

 Test for libraries that are included in the `test` directory. The `test` can be run from the directory using 

   ```sh
   $ py.test test_component.py
   ```

<p align="right">(<a href="#top">back to top</a>)</p>



***
<!-- CONTACT -->
## Contact
Tossawon Ng: tossawon120@gmail.com

Project Link: [https://github.com/Tossawon/20220119_TossawonNgamnet/](https://github.com/Tossawon/20220119_TossawonNgamnet/)

<p align="right">(<a href="#top">back to top</a>)</p>
