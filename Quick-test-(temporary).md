## How to build mlpack and mlpack model in ARM

- mlpack
  - During the installation: 2. America -> 106. New_York
```bash
cd ~
apt-get update
apt-get install vim git gcc g++ cmake make libopenblas-dev -y
git clone https://github.com/mlpack/mlpack.git
cd mlpack
sed -i 's/;gfortran;quadmath/;gfortran/g' CMake/FindArmadillo.cmake
apt-get install r-base-dev -y
ln -s /usr/lib/aarch64-linux-gnu/libgfortran.so.5 /usr/lib/aarch64-linux-gnu/libgfortran.so
cmake -DDOWNLOAD_DEPENDENCIES=ON -DBUILD_SHARED_LIBS=OFF -DBLAS_LIBRARIES:FILEPATH="/usr/lib/aarch64-linux-gnu/openblas-pthread/libopenblas.a" -DLAPACK_LIBRARIES:FILEPATH="/usr/lib/aarch64-linux-gnu/openblas-pthread/libopenblas.a" .
make -j 3
make install
```

- mlpack example
```bash
cd ~
git clone https://github.com/shsym/mlpack_examples.git
cd mlpack_examples/
git checkout static_link
cd tools/
apt install python3-pip -y
python3 -m pip install tqdm requests
python3 ./download_data_set.py
cd ../
```

- Simple mnist cnn
```bash
cd ~/mlpack_examples/mnist_cnn/
CXXFLAGS="-static" make
./mnist_cnn

[[ SOME OUTPUT GOES HERE: ONLY DATA LOADING AND TESTING, NOT TRAINING ]]
```

- cifar10 CNN (CIFAR: 230 MB)
```bash
cd ~/mlpack_examples/cifar10_cnn
CXXFLAGS="-static" make
echo "Training..."
./cifar_train
echo "Eval..."
./cifar_eval
```

## OLD
- mlpack model (this repo)
```bash
cd ~
apt-get install wget curl -y
git clone https://github.com/shsym/mlpack_models.git
cd mlpack_models
git checkout 
mkdir -p Downloads
cd Downloads
wget https://boostorg.jfrog.io/artifactory/main/release/1.74.0/source/boost_1_74_0.tar.gz
tar -xf boost_1_74_0.tar.gz
cd boost_1_74_0
./bootstrap.sh
./b2 link=static
./b2 link=static runtime-link=static stage
./b2 link=static runtime-link=static install --prefix=/usr/lib/aarch64-linux-gnu/
cd ../..
cmake -DBUILD_SHARED_LIBS=OFF -DBLAS_LIBRARIES:FILEPATH="/usr/lib/aarch64-linux-gnu/openblas-pthread/libopenblas.a" -DLAPACK_LIBRARIES:FILEPATH="/usr/lib/aarch64-linux-gnu/openblas-pthread/libopenblas.a" OpenMP_CXX_LIBRARIES="/usr/lib/gcc/aarch64-linux-gnu/11/libgomp.a;/usr/lib/aarch64-linux-gnu/libpthread.a" .
make
bin/models_test
```