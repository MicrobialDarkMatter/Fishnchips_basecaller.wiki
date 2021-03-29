# Config description: 

1. Fishnchips config files can be found at `/configs`, e.g. see `test_config.json`
2. Most scripts (such as `run_fishnchips.py`, `train_fishnchips`, etc.) expect config with the `--config`/`-c` flag

## Structure: 
### Model
* signal_window_size - defines how the read signal will be segmented (e.g. 300 long windows) 
* label_window_size - defines the label window size **cap** for each signal window (e.g. 100)
> ! make sure that no corresponding label of a signal window exceeds this cap
* attention_blocks - number of transformer encoder/decoder blocks (e.g. if set to 4, there will be 4 encoder and 4 decoder blocks) 
* cnn_blocks - number of CNN blocks (each block has 3 convolution layers, relu activation, residual connection and dropout layers)
* maxpool_kernel - maxpool kernel size 
> ! signal_window_size % maxpool_kernel == 0  
* maxpool_idx - defines the position of the maxpool layer between CNN blocks (e.g. if set to 3, there are 3 CNN blocks followed by a max pool layer, followed by the rest of the CNN blocks) 
> ! maxpool_idx < cnn_blocks
* d_model - depths of the model (if set to 250, each signal point becomes a 250 vector) 
* dff - the size of the point-wise feed-forward network after the self attention 
* num_heads - number of attention heads
> ! d_model % num_heads == 0
* dropout_rate
