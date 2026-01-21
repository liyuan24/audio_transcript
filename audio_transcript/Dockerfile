FROM nvcr.io/nvidia/pytorch:25.09-py3

# Install ffmpeg (required for audio processing)
RUN apt-get update && \
    apt-get install -y ffmpeg && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Install setuptools-rust (may be needed for tiktoken)
RUN pip install setuptools-rust

# Install OpenAI Whisper
RUN pip install -U openai-whisper

# Set CUDA environment variables
ENV CUDA_HOME=/usr/local/cuda-13.0/
ENV CUDA_PATH=$CUDA_HOME
ENV PATH=$CUDA_HOME/bin:$PATH
ENV LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
ENV C_INCLUDE_PATH=$CUDA_HOME/include:$C_INCLUDE_PATH
ENV CPLUS_INCLUDE_PATH=$CUDA_HOME/include:$CPLUS_INCLUDE_PATH

# The default command is to start a bash shell
CMD ["/bin/bash"]
