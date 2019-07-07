# How to setup the running environment

The notebooks are based on both a [developing branch of d2l-ai](http://numpy.d2l.ai) and [a developing branch of mxnet](http://numpy.mxnet.io). The instructions to setup the environments are slightly more complicated.

## Running from a fresh linux

## Using AWS Sagemaker

By default conda_mxnet_p* environments comes with mxnet-cu100mkl 1.4.0 no matter what type (CPU/GPU) instance it is.

```bash
#!/bin/bash
sudo -u ec2-user -i <<'EOF'

env_name=1day

# Create a new environment
conda create -n $env_name -y
source /home/ec2-user/anaconda3/bin/activate $env_name

# Add kernel to jupyter notebook
sudo /home/ec2-user/anaconda3/envs/JupyterSystemEnv/bin/python -m ipykernel install --name $env_name

cd ~/SageMaker
rm -rf *

# Get notebooks from d2l-en.zip
wget http://numpy.d2l.ai/d2l-en.zip
unzip d2l-en.zip
rm d2l-en.zip

# Remove index.ipynb
rm index.ipynb
for f in chapter*/index.ipynb; do
    rm $f
done

# Set notebooks' default kernel to $env_name
for f in chapter*/*ipynb; do
    sed -i s/\"language_info\":\ {/\"kernelspec\":\ {\"display_name\":\ \"$env_name\",\"language\":\ \"python\",\ \"name\":\ \"$env_name\"\},\"language_info\":\ {/g $f
done

# Get notebooks from 1day-notebooks git
git clone https://github.com/mli/1day-notebooks.git

# Set notebooks' default kernel to $env_name
for f in 1day-notebooks/notebooks-*/*ipynb; do
    sed -i s/\"display_name\":\ \"Python\ 3\"/\"display_name\":\ \"$env_name\"/g $f
    sed -i s/\"name\":\ \"python3\"/\"name\":\ \"$env_name\"/g $f
done

source /home/ec2-user/anaconda3/bin/deactivate

EOF
```
