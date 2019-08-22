# Attention Is All You Need
As we all know,RNN can process the input whose length is arbitrary.<br>
The drawbacks of RNN:<br>
1.Hard to parallel the features of sequences<br>
2.Hard to establish the dependent relationships between the nodes that far from each other.<br>
For 2,there is an example:<br>
**The dog didn't cross the street because it was too wide.**<br>
It is hard for machines to tell 'it' represents dog or street.So there is a need for a new nerual<br>
structure.
## The whole structure
![structure](https://upload-images.jianshu.io/upload_images/10798244-31a4756af65b54fc.png)<br>
Transformer is a structure formed of Sequence to Sequence.It has two parts:**Encoder and Decoder**.<br>
There are four features of Transformer structure:<br>
1. Encoder has 6 layers.And so do the decoder.
2. The bottom of Encoder is the apparent morphology information.After abstract information extracting,the top layer<br>
represents the abstract morphology information.
3. There are six connection lines between the top layer of Encoder and the whole layers of decoder to do Attention.
4. The size and dimension of Encoder an Decoder are same.
![Encoder_Decoder](https://upload-images.jianshu.io/upload_images/10798244-db95b535dc20b28f.png)
The muti-layer nerual structure can establish mobels according to the hierarchical information of the setence.<br>
Encoder has two nerual parts:**Self-Attention** and **Feed Forward**
Self attention can represents the relationships of the words in the different places of one setence.
## Self-Attention 
Attention 表示词与词之间的关联关系，从机器学习的角度，是神经网络隐藏层的一个相似度表示。<br>
Self-Attention 表示句子内部词与词之间的关联关系。（文章开始举的例子中：it,animal）
在Transformer中提出一种扩展性更高、并行度更高的Attention计算方式，它把Attention看作一个基于内容的查询的过程<br?
它会设置3个vector：QueryVector、Key Vector、Value Vector。并且每一个Vector都是通过它的input embedding和权重的矩阵相乘得到的。<br>利用这个Q、K、V进行各种数值的计算，最终得到Attentionscore。
![](https://upload-images.jianshu.io/upload_images/10798244-e7964f16ee10d4b8.png)
## Muti-head Attention
把Q,K,V通过参数矩阵映射一下，然后再做Attention，把这个过程重复做H次，然后拼接起来
## Positional Encoding
原来的模型不能存储序列的顺序。Position Embedding（位置向量）把每个位置编号，每个编号对应一个向量，结合位置向量和词向量，就给<br>每个词都引入了一定的位置信息。
## Position-wise Feed-Forward Networks
![](https://upload-images.jianshu.io/upload_images/10798244-4361e2a3be313b71.png)
![](https://upload-images.jianshu.io/upload_images/10798244-37ffc2cca3ca509d.png)
## Residual connection and layer-normalization
Residual connection从输入的部分（图中虚线部分）实际连到输出层的部分，把输入的信息原封不动copy到输出的部分，减少信息损失。
![](https://upload-images.jianshu.io/upload_images/10798244-bd0dc7648aa3cd1d.png)
layer-normalization 保证训练的稳定性，防止某些层中由于某些位置过大或者过小导致数值过大或者过小。<br>
每个子网络后面都要加上Residual 和 normalization 能使得深层神经网络训练更加顺利。
![](https://upload-images.jianshu.io/upload_images/10798244-936880208ef333cc.png)
## Encoder-Decoder Attention
Decoder部分除了Self-Attention 之外，还有Encoder-Decoder Attention.
# Conclusion
![](https://upload-images.jianshu.io/upload_images/10798244-7e067ff084c67b01.png)
1. 将底层的词的输入转化为embedding的输入，X1、X2
2. 加上“Positional Encoding”的输入
3. 输入到第一个Encoder当中，经过self-Attention层，直连的“Residual connection”和归一化层，得到的输出
4. 将其输入到前馈神经网络中，前馈神经网络出来之后再经过直连层和归一化层，这样就完成了一个Encoder部分
5. 再以这个输入到第二个Encoder之后，它会把第二个Encoder的输出（这里由于只有两层，所以第二个Encoder就是最后Encoder）作为第一个<br>Decoder的输入，也是依次进行上面的过程
6. 最后就是通过一个liner层之后由softmax层转化概率输出
![](https://upload-images.jianshu.io/upload_images/10798244-e3210c74e6d223f0.png)<br>
论文： [ Attention Is All You Need](https://arxiv.org/abs/1706.03762)