<div align="center">

# Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views

[Wesley Khademi](https://wkhademi.github.io), [Li Fuxin](https://web.engr.oregonstate.edu/~lif/)  
Oregon State University

<a href="https://wkhademi.github.io/invisisplat/"><img src='https://img.shields.io/badge/arXiv-Paper-red?logo=arxiv&logoColor=white' alt='arXiv'></a>
<a href='https://wkhademi.github.io/invisisplat/'><img src='https://img.shields.io/badge/Project_Page-Website-green?logo=googlechrome&logoColor=white' alt='Project Page'></a>

</div>

Abstract: *Novel view synthesis methods such as 3D Gaussian Splatting degrade under sparse-view settings, suffering from an inability to extrapolate beyond observed regions. To enable high fidelity reconstruction and rendering from sparse views, inpainting of sparsely observed areas and completion of occluded regions is required. Unlike existing approaches. that perform these tasks using 2D inpainting diffusion models or geometric-only 3D completion models, we propose a fully 3D scene completion framework, called InvisiSplat, that performs geometry and appearance completion directly in 3D. Our method consists of a Gaussian Splat VAE which learns a sparse point cloud latent space that predicts Gaussian Splat parameters from the latents, as well as a two-step flow model that learns to generate samples conditioned on the point cloud latents, different from other approaches that use tokens without 3D coordinates. Our flow model utilizes alternating local 3D attention and global attention, balancing the need for precise local geometry and large-scale spatial context. Across several indoor datasets, we demonstrate that our method produces 33% - 93% higher fidelity 3D geometry over prior work while attaining competitive performance on appearance metrics when compared to existing approaches.*

# Code Coming Soon...
