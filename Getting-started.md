## Environment setup: 

``` sh
screen
export HOME=$PWD
echo $HOME
python3 -m venv env
source env/bin/activate
pip install cmind
cm init
chmod +x run.sh
