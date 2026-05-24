[34m0.00.130.064[0m [32mI [0msrv    load_model: loading model '/home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf'
[34m0.00.130.109[0m [32mI [0mcommon_init_result: fitting params to device memory ...
[34m0.00.130.110[0m [32mI [0mcommon_init_result: (for bugs during this step try to reproduce them with -fit off, or provide --verbose logs if the bug only occurs with -fit on)
[34m0.00.130.118[0m [32mI [0mcommon_params_fit_impl: getting device memory data for initial parameters:
[34m0.00.173.393[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.173.415[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.173.420[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.173.421[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.173.422[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.173.424[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.173.425[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.173.425[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.173.426[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.173.426[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.173.426[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.173.426[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.173.427[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.173.428[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.173.428[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.173.429[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.173.429[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.173.430[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.173.439[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.173.439[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.173.439[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.173.440[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.173.440[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.173.440[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.173.440[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.173.441[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.173.442[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.173.443[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.173.443[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.173.444[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.173.444[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.173.444[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.173.444[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.173.444[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.173.445[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.173.445[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.173.445[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.173.445[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.173.446[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.173.446[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.190.628[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.195.043[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.211.423[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.211.425[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.211.426[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.211.426[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.211.427[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.211.428[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.211.428[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.211.428[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.211.429[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.211.429[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.211.430[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.211.430[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.211.432[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.211.432[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.211.432[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.211.433[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.211.433[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.211.435[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.211.437[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.211.441[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.211.714[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32572 MiB free
[34m0.00.284.336[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.298.483[0m [32mI [0mload: 0 unused tokens
[34m0.00.298.493[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.298.493[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.298.493[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.298.494[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.298.494[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.298.494[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.298.495[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.298.495[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.298.495[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.298.495[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.298.739[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.299.939[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.300.007[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.300.181[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.302.295[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.302.615[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.305.736[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.310.033[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.311.201[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.312.091[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.312.763[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.313.649[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.322.148[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.322.149[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.322.149[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.322.150[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.322.150[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.322.150[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.322.507[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.369.373[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.369.383[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.369.383[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.369.383[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.369.384[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.369.384[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.369.384[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.369.385[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.369.388[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.369.389[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.369.389[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.369.389[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.369.390[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.369.390[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.369.390[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.369.392[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.369.393[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.369.394[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.369.394[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.369.395[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.369.395[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.369.396[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.369.396[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.369.396[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.369.396[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.369.397[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.369.397[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.369.397[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.369.397[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.369.397[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.369.398[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.369.398[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.369.398[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.369.398[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.369.399[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.369.399[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.369.399[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.369.400[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.369.400[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.369.400[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.369.400[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.369.400[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.369.400[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.369.400[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.369.401[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.369.401[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.369.401[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.369.401[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.369.402[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.369.403[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.369.403[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.369.403[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.369.403[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.369.403[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.369.403[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.369.404[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.369.404[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.369.404[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.369.404[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.369.404[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.369.404[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.369.404[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.369.404[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.369.405[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.369.405[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.369.405[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.369.405[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.369.405[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.369.405[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.369.406[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.372.539[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.542[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.542[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.543[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.543[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.543[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.543[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.543[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.543[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.543[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.543[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.543[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.544[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.544[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.544[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.544[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.544[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.544[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.544[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.544[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.544[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.545[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.546[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.547[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.547[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.547[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.547[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.547[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.547[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.547[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.547[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.547[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.548[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.549[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.549[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.549[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.549[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.549[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.549[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.372.652[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.372.660[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.372.664[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.372.667[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.372.671[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.372.674[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.372.677[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.372.685[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.372.689[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.372.692[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.372.695[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.372.697[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.372.700[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.372.703[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.372.707[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.372.709[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.372.712[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.372.715[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.372.718[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.372.720[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.372.723[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.372.726[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.372.729[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.372.731[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.372.733[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.372.737[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.372.739[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.372.742[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.372.744[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.372.747[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.372.749[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.372.752[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.372.755[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.372.757[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.372.760[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.372.762[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.372.766[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.372.768[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.372.770[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.372.773[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.372.775[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.372.778[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.372.780[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.372.783[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.372.785[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.372.788[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.372.790[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.372.796[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.372.798[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.372.800[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.372.806[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.372.808[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.372.811[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.372.813[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.372.816[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.372.818[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.372.820[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.372.823[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.372.826[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.372.829[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.372.832[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.372.834[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.372.837[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.372.839[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.372.842[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.372.844[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.372.846[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.372.849[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.372.851[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.372.855[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.372.857[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.372.860[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.372.862[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.372.865[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.372.867[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.372.870[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.372.872[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.372.875[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.372.877[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.372.879[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.372.884[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.372.887[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.372.889[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.372.891[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.372.894[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.372.896[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.372.899[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.372.901[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.372.904[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.372.906[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.372.908[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.372.912[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.372.914[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.372.917[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.372.919[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.372.921[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.372.924[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.372.926[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.372.929[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.372.931[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.372.935[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.372.937[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.372.940[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.372.946[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.372.949[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.372.951[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.372.954[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.372.956[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.372.958[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.372.961[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.372.963[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.372.966[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.372.968[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.372.971[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.372.974[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.372.977[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.372.979[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.372.981[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.372.984[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.372.986[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.372.988[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.372.991[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.372.993[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.372.995[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.372.998[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.373.002[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.373.004[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.373.007[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.373.009[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.373.011[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.373.014[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.373.016[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.373.018[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.373.021[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.373.023[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.373.025[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.373.028[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.373.031[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.373.034[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.373.037[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.373.039[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.373.042[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.373.044[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.373.047[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.373.049[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.373.052[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.373.054[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.373.058[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.373.060[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.373.063[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.373.065[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.373.068[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.373.071[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.373.074[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.373.077[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.373.079[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.373.084[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.373.087[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.373.092[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.373.094[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.373.097[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.373.099[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.373.102[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.373.105[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.373.107[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.373.110[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.373.112[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.373.115[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.373.117[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.373.121[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.373.123[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.373.126[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.373.129[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.373.131[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.373.134[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.373.136[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.373.139[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.373.142[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.373.144[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.373.147[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.373.150[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.373.153[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.373.156[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.373.158[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.373.161[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.373.165[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.373.168[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.373.170[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.373.173[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.373.175[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.373.178[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.373.181[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.373.185[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.373.187[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.373.190[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.373.192[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.373.195[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.373.198[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.373.200[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.373.203[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.373.205[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.373.208[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.373.210[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.373.214[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.373.218[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.373.220[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.373.224[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.373.226[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.373.229[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.373.234[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.373.237[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.373.240[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.373.242[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.373.245[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.373.248[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.373.251[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.373.254[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.373.256[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.373.259[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.373.262[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.373.264[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.373.267[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.373.272[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.373.274[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.373.277[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.373.280[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.373.283[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.373.285[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.373.288[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.373.303[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.373.305[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.373.308[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.373.310[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.373.313[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.373.316[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.373.318[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.373.322[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.373.324[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.373.327[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.373.329[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.373.332[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.373.334[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.373.337[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.373.339[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.373.342[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.373.345[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.373.347[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.373.351[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.373.353[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.373.356[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.373.358[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.373.361[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.373.363[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.373.366[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.373.368[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.373.371[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.373.373[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.373.376[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.373.380[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.373.383[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.373.386[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.373.388[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.373.394[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.373.396[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.373.399[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.373.402[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.373.405[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.373.407[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.373.410[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.373.412[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.373.416[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.373.418[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.373.421[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.373.424[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.373.426[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.373.429[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.373.431[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.373.434[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.373.437[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.373.440[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.373.443[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.373.446[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.373.449[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.373.451[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.373.454[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.373.457[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.373.466[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.373.468[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.373.471[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.373.473[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.373.476[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.373.478[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.373.482[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.373.484[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.373.487[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.373.489[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.373.492[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.373.494[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.373.497[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.373.500[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.373.502[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.373.505[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.373.507[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.373.511[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.373.513[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.373.516[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.373.518[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.373.521[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.373.523[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.373.526[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.373.528[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.373.531[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.373.535[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.373.537[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.373.541[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.373.546[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.373.549[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.373.551[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.373.554[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.373.557[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.373.559[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.373.562[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.373.565[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.373.567[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.373.570[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.373.574[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.373.576[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.373.579[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.373.581[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.373.584[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.373.586[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.373.588[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.373.591[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.373.593[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.373.596[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.373.599[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.373.603[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.373.605[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.373.608[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.373.611[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.373.614[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.373.616[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.373.619[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.373.621[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.373.624[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.373.626[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.373.629[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.373.632[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.373.639[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.373.642[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.373.645[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.373.647[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.373.650[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.373.653[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.373.655[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.373.658[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.373.661[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.373.663[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.373.666[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.373.670[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.373.672[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.373.675[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.373.677[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.373.680[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.373.683[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.373.686[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.373.689[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.373.691[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.373.697[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.373.700[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.373.703[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.373.706[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.373.708[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.373.711[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.373.714[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.373.716[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.373.719[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.373.721[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.373.725[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.373.727[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.373.730[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.373.733[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.373.736[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.373.739[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.373.741[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.373.744[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.373.746[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.373.749[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.373.751[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.373.754[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.373.757[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.373.760[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.373.764[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.373.766[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.373.769[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.373.772[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.373.775[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.373.778[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.373.781[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.373.783[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.373.786[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.373.789[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.373.791[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.373.795[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.373.798[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.373.801[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.373.803[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.373.806[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.373.809[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.373.811[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.373.814[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.373.817[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.373.819[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.373.822[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.373.825[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.373.828[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.373.831[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.373.834[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.373.838[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.373.840[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.373.843[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.373.849[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.373.852[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.373.854[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.373.857[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.373.862[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.373.865[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.373.868[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.373.871[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.373.873[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.373.876[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.373.879[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.373.882[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.373.884[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.373.887[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.373.890[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.373.893[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.373.896[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.373.899[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.373.901[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.373.904[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.373.907[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.373.910[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.373.912[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.373.915[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.373.918[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.373.921[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.373.924[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.373.927[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.373.930[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.373.932[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.373.935[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.373.938[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.373.940[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.373.943[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.373.946[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.373.949[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.373.952[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.373.954[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.373.958[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.373.961[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.373.963[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.373.966[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.373.969[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.373.972[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.373.974[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.373.977[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.373.979[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.373.982[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.373.985[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.373.988[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.373.992[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.373.995[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.373.998[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.374.004[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.374.006[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.374.009[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.374.012[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.374.015[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.374.017[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.374.020[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.374.024[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.374.026[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.374.029[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.374.032[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.374.035[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.374.037[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.374.040[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.374.043[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.374.045[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.374.048[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.374.051[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.374.054[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.374.057[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.374.059[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.374.062[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.374.065[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.374.068[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.374.071[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.374.073[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.374.076[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.374.079[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.374.081[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.374.085[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.374.088[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.374.091[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.374.094[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.374.096[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.374.099[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.374.102[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.374.105[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.374.108[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.374.111[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.374.114[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.374.118[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.374.120[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.374.123[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.374.126[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.374.129[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.374.132[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.374.134[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.374.137[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.374.140[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.374.143[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.374.147[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.374.150[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.374.154[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.374.160[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.374.163[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.374.166[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.374.169[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.374.172[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.374.175[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.374.178[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.374.181[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.374.183[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.374.186[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.374.190[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.374.193[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.374.196[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.374.199[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.374.201[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.374.204[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.374.207[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.374.210[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.374.213[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.374.216[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.374.218[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.374.222[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.374.225[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.374.228[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.374.231[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.374.234[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.374.237[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.374.239[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.374.242[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.374.245[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.374.248[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.374.251[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.374.254[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.374.257[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.374.260[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.374.263[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.374.266[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.374.269[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.374.272[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.374.275[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.374.278[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.374.280[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.374.283[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.374.287[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.374.290[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.374.293[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.374.296[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.374.298[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.374.301[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.374.304[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.374.308[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.374.311[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.374.314[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.374.320[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.374.324[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.374.327[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.374.330[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.374.333[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.374.336[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.374.339[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.374.342[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.374.345[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.374.348[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.374.351[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.374.354[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.374.358[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.374.361[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.374.364[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.374.367[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.374.369[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.374.372[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.374.375[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.374.378[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.374.381[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.374.384[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.374.386[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.374.390[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.374.393[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.374.396[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.374.399[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.374.402[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.374.404[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.374.407[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.374.410[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.374.413[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.374.416[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.374.419[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.374.421[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.374.425[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.374.428[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.374.431[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.374.434[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.374.437[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.374.440[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.374.443[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.374.445[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.374.448[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.374.451[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.374.454[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.374.457[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.374.460[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.374.463[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.374.466[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.374.471[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.374.473[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.374.476[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.374.482[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.374.485[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.374.488[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.374.491[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.374.495[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.374.498[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.374.501[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.374.504[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.374.506[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.374.509[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.374.512[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.374.515[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.374.518[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.374.521[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.374.524[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.374.527[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.374.530[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.374.533[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.374.536[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.374.539[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.374.568[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.374.572[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.374.575[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.374.578[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.374.581[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.374.584[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.374.588[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.374.591[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.374.594[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.374.597[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.374.600[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.374.603[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.374.606[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.374.609[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.374.612[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.374.615[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.374.618[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.374.622[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.374.625[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.374.628[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.374.631[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.374.636[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.374.639[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.374.642[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.374.645[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.374.648[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.374.651[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.374.653[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.374.657[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.374.660[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.374.665[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.374.668[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.374.670[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.374.677[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.374.680[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.374.683[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.374.686[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.374.689[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.374.691[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.374.695[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.374.699[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.374.702[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.374.704[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.374.708[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.374.711[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.374.714[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.374.716[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.374.719[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.374.722[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.374.726[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.374.728[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.374.732[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.374.735[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.374.738[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.374.741[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.374.744[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.374.747[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.374.751[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.374.754[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.374.757[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.374.759[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.374.763[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.374.766[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.374.769[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.374.772[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.374.775[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.374.778[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.374.782[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.374.785[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.374.788[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.374.791[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.374.794[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.374.797[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.374.801[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.374.804[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.374.807[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.374.810[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.374.813[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.374.816[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.374.819[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.374.822[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.374.825[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.374.828[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.374.832[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.374.836[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.374.839[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.374.846[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.374.849[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.374.852[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.374.855[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.374.858[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.374.861[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.374.864[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.374.867[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.374.870[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.374.874[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.374.878[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.374.881[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.374.884[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.374.887[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.374.890[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.374.893[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.374.896[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.374.899[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.374.902[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.374.905[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.374.909[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.374.912[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.374.915[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.374.918[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.374.921[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.374.924[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.374.927[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.374.930[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.374.934[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.374.937[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.374.940[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.374.944[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.374.947[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.374.950[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.374.953[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.374.956[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.374.959[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.374.962[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.374.966[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.374.969[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.374.972[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.374.975[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.374.978[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.374.982[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.374.985[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.374.988[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.374.991[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.374.994[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.374.997[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.375.000[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.375.005[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.375.008[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.375.011[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.375.018[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.375.022[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.375.025[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.375.028[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.375.031[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.375.034[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.375.037[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.375.040[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.375.043[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.375.046[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.375.049[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.375.052[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.375.056[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.375.060[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.375.063[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.375.066[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.375.069[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.375.072[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.375.075[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.375.078[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.375.081[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.375.085[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.375.088[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.375.092[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.375.095[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.375.098[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.375.101[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.375.104[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.375.108[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.375.111[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.375.114[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.375.117[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.375.120[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.375.123[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.375.127[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.375.131[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.375.134[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.375.137[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.375.141[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.375.144[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.375.147[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.375.150[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.375.153[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.375.157[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.375.160[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.375.164[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.375.167[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.375.170[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.375.173[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.375.177[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.375.182[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.375.185[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.375.188[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.375.196[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.375.199[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.375.202[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.375.207[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.375.210[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.375.213[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.375.217[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.375.221[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.375.226[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.375.230[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.375.233[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.375.241[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.375.245[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.375.248[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.375.253[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.375.256[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.375.260[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.375.264[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.375.268[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.375.271[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.375.279[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.376.340[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.376.488[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.376.489[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.376.489[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.376.492[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.376.492[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.380.380[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.380.382[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.380.382[0m [32mI [0mllama_context: n_ctx         = 262144
[34m0.00.380.382[0m [32mI [0mllama_context: n_ctx_seq     = 262144
[34m0.00.380.383[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.380.383[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.380.383[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.380.384[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.380.384[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.380.385[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.380.386[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.380.386[0m [32mI [0mllama_context: n_rs_seq      = 2
[34m0.00.380.388[0m [32mI [0mBuild with Macros:
[34m0.00.380.388[0m [32mI [0m  GGML_SYCL_FORCE_MMQ: no
[34m0.00.380.388[0m [32mI [0m  GGML_SYCL_F16: yes
[34m0.00.380.389[0m [32mI [0m  GGML_SYCL_GRAPH: yes
[34m0.00.380.389[0m [32mI [0m  GGML_SYCL_DNNL: yes
[34m0.00.380.389[0m [32mI [0m  GGML_SYCL_SUPPORT_LEVEL_ZERO: yes
[34m0.00.380.389[0m [32mI [0mRunning with Environment Variables:
[34m0.00.380.389[0m [32mI [0m  GGML_SYCL_DEBUG: 0
[34m0.00.380.389[0m [32mI [0m  GGML_SYCL_DISABLE_OPT: 0
[34m0.00.380.389[0m [32mI [0m  GGML_SYCL_DISABLE_GRAPH: 0
[34m0.00.380.389[0m [32mI [0m  GGML_SYCL_ENABLE_LEVEL_ZERO: 1
[34m0.00.380.389[0m [32mI [0m  GGML_SYCL_DISABLE_DNN: 0
[34m0.00.380.389[0m [32mI [0m  GGML_SYCL_PRIORITIZE_DMMV: 0
[34m0.00.380.390[0m [32mI [0m  GGML_SYCL_USE_ASYNC_MEM_OP: 1
[34m0.00.380.390[0m [32mI [0m  GGML_SYCL_ENABLE_FLASH_ATTN: 1
[34m0.00.380.391[0m [32mI [0mFound 1 SYCL devices:
[34m0.00.380.391[0m [32mI [0m|  |                   |                                       |       |Max    |        |Max  |Global |                     |
[34m0.00.380.392[0m [32mI [0m|  |                   |                                       |       |compute|Max work|sub  |mem    |                     |
[34m0.00.380.392[0m [32mI [0m|ID|        Device Type|                                   Name|Version|units  |group   |group|size   |       Driver version|
[34m0.00.380.392[0m [32mI [0m|--|-------------------|---------------------------------------|-------|-------|--------|-----|-------|---------------------|
[34m0.00.380.426[0m [32mI [0m| 0| [level_zero:gpu:0]|                Intel Graphics [0xe223]|   20.2|    256|    1024|   32| 34242M|         1.15.37833+4|
[34m0.00.380.427[0m [32mI [0mSYCL Optimization Feature:
[34m0.00.380.427[0m [32mI [0m|ID|        Device Type|Reorder|
[34m0.00.380.427[0m [32mI [0m|--|-------------------|-------|
[34m0.00.380.430[0m [32mI [0m| 0| [level_zero:gpu:0]|      Y|
[34m0.00.380.432[0m [32mI [0m[MTP-DIAG] ggml_backend_sycl_init(device=0) - backend #1 created
[34m0.00.380.436[0m [33mD set_abort_callback: call
[0m[34m0.00.380.468[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.383.036[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.383.038[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.383.038[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.383.039[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.383.045[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.383.045[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.383.045[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.383.045[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.383.046[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.383.047[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.383.048[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.383.048[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.383.049[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.383.049[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.383.049[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.383.049[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.383.050[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.383.050[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.383.050[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.383.050[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.383.051[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.383.051[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.383.051[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.383.051[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.383.052[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.383.052[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.383.052[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.383.052[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.383.053[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.383.053[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.383.053[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.383.053[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.383.053[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.383.053[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.383.054[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.383.054[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.383.055[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.383.055[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.383.055[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.383.055[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.383.056[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.383.056[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.383.056[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.383.056[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.383.056[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.383.056[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.383.057[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.383.057[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.383.057[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.383.057[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.383.057[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.383.057[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.383.058[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.383.058[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.383.058[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.383.058[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.383.059[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.383.059[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.383.060[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.383.060[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.383.060[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.383.060[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.383.060[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.383.060[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.383.061[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.383.062[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.383.064[0m [32mI [0mllama_kv_cache: size = 16384.00 MiB (262144 cells,  16 layers,  1/1 seqs), K (f16): 8192.00 MiB, V (f16): 8192.00 MiB
[34m0.00.383.064[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.383.065[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.383.067[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.383.069[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.383.069[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.383.070[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.383.070[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.383.070[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.383.070[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.383.071[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.383.071[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.383.071[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.383.071[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.383.071[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.383.071[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.383.072[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.383.072[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.383.072[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.383.072[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.383.072[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.383.073[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.383.074[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.383.074[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.383.074[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.383.074[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.383.075[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.383.075[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.383.075[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.383.075[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.383.075[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.383.075[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.383.076[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.383.076[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.383.076[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.383.076[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.383.076[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.383.077[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.383.077[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.383.077[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.383.077[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.383.077[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.383.078[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.383.078[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.383.078[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.383.078[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.383.078[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.383.078[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.383.079[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.383.079[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.383.079[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.383.079[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.383.079[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.383.080[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.383.080[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.383.080[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.383.080[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.383.081[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.383.081[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.383.081[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.383.082[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.383.082[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.383.082[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.383.082[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.383.082[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.383.083[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.383.083[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.383.083[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.411.051[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   448.88 MiB
[34m0.00.411.059[0m [32mI [0mllama_memory_recurrent: size =  448.88 MiB (     1 cells,  65 layers,  1 seqs  2 rs_seq), R (f32):   16.88 MiB, S (f32):  432.00 MiB
[34m0.00.411.060[0m [33mD llama_context: enumerating backends
[0m[34m0.00.411.065[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.411.068[0m [32mI [0msched_reserve: reserving ...
[34m0.00.411.070[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.418.723[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.418.729[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.418.730[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.419.430[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.419.431[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.419.431[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.420.051[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.420.052[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.420.629[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.420.630[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.421.037[0m [32mI [0m[MTP-DIAG] SYCL default_queue(device=0,stream=0) addr=0x3c967198
[34m0.00.421.650[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.422.232[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.422.811[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   824.02 MiB
[34m0.00.422.812[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.00.422.812[0m [32mI [0msched_reserve: graph nodes  = 4328
[34m0.00.422.812[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.422.813[0m [32mI [0msched_reserve: reserve took 11.74 ms, sched copies = 1
[34m0.00.422.994[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.422.995[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 32059 + (34043 = 16386 +   16832 +     824) +      -33447 |
[34m0.00.422.995[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                   1214 =   682 +       0 +     532                |
[34m0.00.448.295[0m [32mI [0mcommon_params_fit_impl: projected to use 34043 MiB of device memory vs. 32059 MiB of free device memory
[34m0.00.448.298[0m [32mI [0mcommon_params_fit_impl: cannot meet free memory target of 1024 MiB, need to reduce device memory by 3008 MiB
[34m0.00.479.246[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.479.265[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.479.267[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.479.268[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.479.268[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.479.271[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.479.272[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.479.273[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.479.273[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.479.273[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.479.273[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.479.273[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.479.274[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.479.275[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.479.275[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.479.275[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.479.276[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.479.276[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.479.281[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.479.282[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.479.282[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.479.282[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.479.282[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.479.282[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.479.283[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.479.284[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.479.285[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.479.285[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.479.286[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.479.286[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.479.286[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.479.287[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.479.287[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.479.287[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.479.287[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.479.287[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.479.288[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.479.288[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.479.288[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.479.288[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.495.825[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.500.257[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.516.756[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.516.757[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.516.758[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.516.758[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.516.758[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.516.760[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.516.761[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.516.761[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.516.761[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.516.762[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.516.762[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.516.762[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.516.763[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.516.763[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.516.764[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.516.764[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.516.764[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.516.765[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.516.765[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.516.767[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.516.823[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32508 MiB free
[34m0.00.581.639[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.594.703[0m [32mI [0mload: 0 unused tokens
[34m0.00.594.712[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.594.712[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.594.712[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.594.712[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.594.713[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.594.713[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.594.713[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.594.713[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.594.714[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.594.714[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.594.936[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.596.136[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.596.216[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.596.392[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.598.529[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.598.854[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.601.978[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.606.268[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.607.432[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.608.347[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.609.020[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.609.905[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.618.447[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.618.449[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.618.449[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.618.450[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.618.450[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.618.450[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.618.819[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.665.575[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.665.582[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.665.582[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.665.583[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.665.583[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.665.583[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.665.583[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.665.583[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.665.587[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.665.587[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.665.587[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.665.588[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.665.588[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.665.588[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.665.588[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.665.589[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.665.589[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.665.590[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.665.591[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.665.592[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.665.592[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.665.592[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.665.592[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.665.592[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.665.592[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.665.593[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.665.593[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.665.593[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.665.593[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.665.593[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.665.593[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.665.594[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.665.594[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.665.594[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.665.595[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.665.595[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.665.595[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.665.596[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.665.596[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.665.596[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.665.596[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.665.596[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.665.596[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.665.596[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.665.596[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.665.597[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.665.597[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.665.597[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.665.597[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.665.598[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.665.598[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.665.598[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.665.598[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.665.598[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.665.599[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.665.599[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.665.599[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.665.599[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.665.599[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.665.599[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.665.599[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.665.599[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.665.600[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.665.600[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.665.600[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.665.600[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.665.600[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.665.600[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.665.600[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.665.601[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.665.650[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.650[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.650[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.650[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.650[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.650[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.651[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.651[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.651[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.651[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.651[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.651[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.651[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.651[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.651[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.652[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.652[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.652[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.652[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.652[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.652[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.652[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.652[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.652[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.653[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.653[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.653[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.653[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.653[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.653[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.653[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.653[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.653[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.654[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.655[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.656[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.656[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.656[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.656[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.656[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.656[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.656[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.656[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.656[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.657[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.657[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.657[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.657[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.665.716[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.665.722[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.665.726[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.665.729[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.665.732[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.665.735[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.665.741[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.665.745[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.665.748[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.665.752[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.665.754[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.665.757[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.665.759[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.665.762[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.665.765[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.665.768[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.665.770[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.665.773[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.665.776[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.665.778[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.665.781[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.665.784[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.665.787[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.665.800[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.665.803[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.665.805[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.665.809[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.665.811[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.665.814[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.665.816[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.665.819[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.665.822[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.665.825[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.665.827[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.665.830[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.665.833[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.665.835[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.665.839[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.665.841[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.665.843[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.665.846[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.665.849[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.665.851[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.665.854[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.665.857[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.665.876[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.665.879[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.665.883[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.665.886[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.665.889[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.665.894[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.665.897[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.665.899[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.665.902[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.665.904[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.665.907[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.665.909[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.665.912[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.665.915[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.665.918[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.665.921[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.665.924[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.665.926[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.665.928[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.665.931[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.665.933[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.665.936[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.665.938[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.665.941[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.665.943[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.665.946[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.665.949[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.665.952[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.665.954[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.665.957[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.665.959[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.665.962[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.665.964[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.665.966[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.665.969[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.665.971[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.665.974[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.665.977[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.665.979[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.665.982[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.665.984[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.665.987[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.665.989[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.665.991[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.665.994[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.665.997[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.665.999[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.666.004[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.666.006[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.666.009[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.666.011[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.666.013[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.666.016[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.666.018[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.666.021[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.666.024[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.666.027[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.666.029[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.666.036[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.666.038[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.666.041[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.666.043[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.666.045[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.666.048[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.666.050[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.666.053[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.666.055[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.666.058[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.666.061[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.666.063[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.666.066[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.666.069[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.666.071[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.666.074[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.666.076[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.666.078[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.666.081[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.666.083[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.666.086[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.666.088[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.666.091[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.666.094[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.666.097[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.666.099[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.666.102[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.666.104[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.666.106[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.666.109[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.666.111[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.666.113[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.666.116[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.666.118[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.666.122[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.666.124[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.666.127[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.666.130[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.666.132[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.666.135[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.666.138[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.666.140[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.666.143[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.666.145[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.666.148[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.666.151[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.666.153[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.666.156[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.666.159[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.666.162[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.666.166[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.666.168[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.666.171[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.666.176[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.666.179[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.666.182[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.666.185[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.666.188[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.666.190[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.666.193[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.666.195[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.666.198[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.666.200[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.666.203[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.666.206[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.666.208[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.666.210[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.666.214[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.666.216[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.666.219[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.666.221[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.666.224[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.666.226[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.666.229[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.666.231[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.666.234[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.666.237[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.666.239[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.666.243[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.666.245[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.666.248[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.666.250[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.666.253[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.666.255[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.666.258[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.666.260[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.666.263[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.666.265[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.666.268[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.666.271[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.666.274[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.666.276[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.666.279[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.666.281[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.666.284[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.666.286[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.666.289[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.666.291[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.666.294[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.666.296[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.666.299[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.666.302[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.666.305[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.666.309[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.666.311[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.666.313[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.666.319[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.666.321[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.666.324[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.666.326[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.666.328[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.666.331[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.666.334[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.666.337[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.666.339[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.666.342[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.666.344[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.666.347[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.666.349[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.666.352[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.666.354[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.666.357[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.666.359[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.666.363[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.666.365[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.666.367[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.666.370[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.666.372[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.666.375[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.666.377[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.666.380[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.666.382[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.666.385[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.666.387[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.666.391[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.666.393[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.666.396[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.666.398[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.666.400[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.666.403[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.666.405[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.666.408[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.666.410[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.666.413[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.666.415[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.666.419[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.666.421[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.666.423[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.666.426[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.666.428[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.666.431[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.666.433[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.666.436[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.666.438[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.666.441[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.666.443[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.666.448[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.666.450[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.666.453[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.666.458[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.666.461[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.666.463[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.666.466[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.666.468[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.666.470[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.666.473[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.666.475[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.666.479[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.666.481[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.666.484[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.666.486[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.666.489[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.666.491[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.666.494[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.666.496[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.666.498[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.666.501[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.666.503[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.666.506[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.666.509[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.666.512[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.666.514[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.666.517[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.666.519[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.666.522[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.666.524[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.666.526[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.666.529[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.666.531[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.666.534[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.666.537[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.666.539[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.666.542[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.666.544[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.666.547[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.666.549[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.666.552[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.666.554[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.666.557[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.666.559[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.666.561[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.666.565[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.666.567[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.666.570[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.666.572[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.666.575[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.666.577[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.666.579[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.666.582[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.666.586[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.666.588[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.666.591[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.666.597[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.666.600[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.666.602[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.666.605[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.666.607[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.666.610[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.666.612[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.666.615[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.666.617[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.666.620[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.666.622[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.666.626[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.666.628[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.666.631[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.666.636[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.666.639[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.666.641[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.666.644[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.666.646[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.666.648[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.666.651[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.666.653[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.666.657[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.666.659[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.666.662[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.666.665[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.666.667[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.666.669[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.666.672[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.666.675[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.666.677[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.666.679[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.666.682[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.666.686[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.666.688[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.666.691[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.666.693[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.666.696[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.666.699[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.666.701[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.666.704[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.666.706[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.666.709[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.666.711[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.666.715[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.666.717[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.666.720[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.666.722[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.666.725[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.666.728[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.666.731[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.666.734[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.666.736[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.666.742[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.666.744[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.666.747[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.666.751[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.666.754[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.666.757[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.666.759[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.666.762[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.666.764[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.666.767[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.666.770[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.666.772[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.666.775[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.666.777[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.666.780[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.666.783[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.666.786[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.666.788[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.666.790[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.666.793[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.666.796[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.666.799[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.666.801[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.666.804[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.666.807[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.666.810[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.666.813[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.666.815[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.666.818[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.666.821[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.666.824[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.666.827[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.666.829[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.666.832[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.666.834[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.666.837[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.666.841[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.666.843[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.666.846[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.666.848[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.666.851[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.666.853[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.666.856[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.666.859[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.666.861[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.666.864[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.666.866[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.666.870[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.666.872[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.666.875[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.666.879[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.666.881[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.666.884[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.666.890[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.666.893[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.666.895[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.666.898[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.666.900[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.666.904[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.666.906[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.666.909[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.666.912[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.666.914[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.666.917[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.666.920[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.666.922[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.666.925[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.666.927[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.666.930[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.666.935[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.666.937[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.666.940[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.666.942[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.666.945[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.666.948[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.666.950[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.666.953[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.666.956[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.666.958[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.666.961[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.666.964[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.666.967[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.666.969[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.666.972[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.666.975[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.666.977[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.666.979[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.666.982[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.666.985[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.666.987[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.666.990[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.666.993[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.666.996[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.666.999[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.667.001[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.667.004[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.667.006[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.667.009[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.667.012[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.667.014[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.667.017[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.667.019[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.667.022[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.667.027[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.667.029[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.667.032[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.667.038[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.667.040[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.667.043[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.667.046[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.667.048[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.667.051[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.667.053[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.667.056[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.667.059[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.667.062[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.667.065[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.667.067[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.667.070[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.667.073[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.667.075[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.667.078[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.667.081[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.667.083[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.667.086[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.667.089[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.667.092[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.667.095[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.667.097[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.667.100[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.667.103[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.667.105[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.667.108[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.667.110[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.667.113[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.667.115[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.667.119[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.667.121[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.667.124[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.667.126[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.667.129[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.667.132[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.667.135[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.667.137[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.667.140[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.667.143[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.667.146[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.667.149[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.667.152[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.667.155[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.667.157[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.667.160[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.667.163[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.667.165[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.667.168[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.667.171[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.667.175[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.667.178[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.667.181[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.667.187[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.667.190[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.667.193[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.667.196[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.667.199[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.667.202[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.667.204[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.667.207[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.667.210[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.667.213[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.667.215[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.667.219[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.667.222[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.667.225[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.667.227[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.667.230[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.667.233[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.667.235[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.667.238[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.667.241[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.667.244[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.667.246[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.667.250[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.667.253[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.667.256[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.667.258[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.667.261[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.667.264[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.667.267[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.667.269[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.667.272[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.667.275[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.667.277[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.667.281[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.667.283[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.667.286[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.667.289[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.667.292[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.667.294[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.667.297[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.667.300[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.667.302[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.667.305[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.667.308[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.667.311[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.667.314[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.667.317[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.667.320[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.667.323[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.667.325[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.667.329[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.667.332[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.667.335[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.667.341[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.667.344[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.667.348[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.667.350[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.667.353[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.667.356[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.667.359[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.667.361[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.667.364[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.667.367[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.667.370[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.667.373[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.667.376[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.667.379[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.667.382[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.667.385[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.667.388[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.667.390[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.667.393[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.667.396[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.667.398[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.667.402[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.667.405[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.667.407[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.667.411[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.667.414[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.667.417[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.667.419[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.667.422[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.667.425[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.667.428[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.667.431[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.667.433[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.667.436[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.667.439[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.667.443[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.667.445[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.667.448[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.667.451[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.667.454[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.667.457[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.667.459[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.667.462[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.667.465[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.667.467[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.667.470[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.667.473[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.667.476[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.667.479[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.667.482[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.667.486[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.667.489[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.667.491[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.667.497[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.667.500[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.667.503[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.667.505[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.667.508[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.667.512[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.667.515[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.667.518[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.667.521[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.667.523[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.667.526[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.667.529[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.667.532[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.667.534[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.667.537[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.667.540[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.667.543[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.667.546[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.667.549[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.667.552[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.667.554[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.667.557[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.667.560[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.667.563[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.667.566[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.667.568[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.667.571[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.667.575[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.667.578[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.667.580[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.667.583[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.667.585[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.667.588[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.667.591[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.667.594[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.667.597[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.667.599[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.667.602[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.667.606[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.667.609[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.667.612[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.667.614[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.667.617[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.667.620[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.667.623[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.667.625[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.667.628[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.667.631[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.667.635[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.667.639[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.667.643[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.667.646[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.667.649[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.667.655[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.667.658[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.667.661[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.667.663[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.667.666[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.667.669[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.667.671[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.667.675[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.667.678[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.667.681[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.667.683[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.667.686[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.667.689[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.667.692[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.667.694[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.667.697[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.667.700[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.667.703[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.667.706[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.667.709[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.667.712[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.667.715[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.667.718[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.667.721[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.667.724[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.667.727[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.667.729[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.667.732[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.667.735[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.667.738[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.667.742[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.667.744[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.667.747[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.667.750[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.667.753[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.667.756[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.667.759[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.667.762[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.667.765[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.667.768[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.667.770[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.667.774[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.667.777[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.667.780[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.667.783[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.667.785[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.667.788[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.667.791[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.667.794[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.667.797[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.667.801[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.667.804[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.667.808[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.667.814[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.667.817[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.667.820[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.667.823[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.667.825[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.667.828[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.667.831[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.667.834[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.667.837[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.667.840[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.667.844[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.667.847[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.667.850[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.667.852[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.667.856[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.667.859[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.667.861[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.667.864[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.667.867[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.667.870[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.667.873[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.667.877[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.667.880[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.667.883[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.667.886[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.667.889[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.667.892[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.667.895[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.667.898[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.667.900[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.667.903[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.667.906[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.667.910[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.667.913[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.667.916[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.667.919[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.667.922[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.667.925[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.667.928[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.667.931[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.667.934[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.667.936[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.667.939[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.667.944[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.667.947[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.667.950[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.667.953[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.667.956[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.667.959[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.667.962[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.667.966[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.667.969[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.667.971[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.667.978[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.667.981[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.667.985[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.667.988[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.667.990[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.667.993[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.667.996[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.667.999[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.668.003[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.668.006[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.668.009[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.668.012[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.668.015[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.668.019[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.668.021[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.668.024[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.668.027[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.668.030[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.668.033[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.668.036[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.668.038[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.668.041[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.668.044[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.668.047[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.668.051[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.668.054[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.668.057[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.668.060[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.668.063[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.668.066[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.668.069[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.668.072[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.668.075[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.668.078[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.668.081[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.668.085[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.668.088[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.668.091[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.668.094[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.668.097[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.668.100[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.668.103[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.668.106[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.668.109[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.668.112[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.668.115[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.668.119[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.668.122[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.668.126[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.668.129[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.668.133[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.668.137[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.668.140[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.668.147[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.668.150[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.668.153[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.668.156[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.668.160[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.668.163[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.668.167[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.668.170[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.668.175[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.668.179[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.668.182[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.668.189[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.668.193[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.668.196[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.668.199[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.668.203[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.668.206[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.668.210[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.668.214[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.668.217[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.668.224[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.669.255[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.669.326[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.669.326[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.669.326[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.669.327[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.669.327[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.672.908[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.672.909[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.672.909[0m [32mI [0mllama_context: n_ctx         = 4096
[34m0.00.672.909[0m [32mI [0mllama_context: n_ctx_seq     = 4096
[34m0.00.672.910[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.672.910[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.672.910[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.672.910[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.672.910[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.672.911[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.672.912[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.672.912[0m [32mI [0mllama_context: n_rs_seq      = 2
[34m0.00.672.912[0m [35mW llama_context: n_ctx_seq (4096) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.00.672.914[0m [32mI [0m[MTP-DIAG] ggml_backend_sycl_init(device=0) - backend #2 created
[34m0.00.672.917[0m [33mD set_abort_callback: call
[0m[34m0.00.672.958[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.672.979[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.672.979[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.672.980[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.672.980[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.672.983[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.672.983[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.672.983[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.672.983[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.672.984[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.672.984[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.672.984[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.672.984[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.672.985[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.672.985[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.672.985[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.672.985[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.672.986[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.672.986[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.672.986[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.672.987[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.672.987[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.672.987[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.672.987[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.672.987[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.672.988[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.672.988[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.672.988[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.672.988[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.672.988[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.672.988[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.672.989[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.672.989[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.672.989[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.672.989[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.672.989[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.672.989[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.672.991[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.672.991[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.672.991[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.672.991[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.672.991[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.672.991[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.672.991[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.672.991[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.672.992[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.672.992[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.672.992[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.672.992[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.672.993[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.672.993[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.672.993[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.672.993[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.672.993[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.672.993[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.672.994[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.672.994[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.672.995[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.672.995[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.672.995[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.672.995[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.672.995[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.672.995[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.672.995[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.672.995[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.672.996[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.672.996[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.672.998[0m [32mI [0mllama_kv_cache: size =  256.00 MiB (  4096 cells,  16 layers,  1/1 seqs), K (f16):  128.00 MiB, V (f16):  128.00 MiB
[34m0.00.672.999[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.672.999[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.673.000[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.673.000[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.673.001[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.673.001[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.673.002[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.673.002[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.673.002[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.673.003[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.673.003[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.673.003[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.673.003[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.673.004[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.673.004[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.673.004[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.673.004[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.673.004[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.673.004[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.673.005[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.673.005[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.673.005[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.673.005[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.673.005[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.673.006[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.673.006[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.673.006[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.673.006[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.673.006[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.673.007[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.673.007[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.673.007[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.673.007[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.673.007[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.673.007[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.673.008[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.673.008[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.673.008[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.673.008[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.673.009[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.673.009[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.673.009[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.673.009[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.673.009[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.673.010[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.673.010[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.673.010[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.673.010[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.673.010[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.673.011[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.673.011[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.673.011[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.673.011[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.673.011[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.673.011[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.673.012[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.673.012[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.673.012[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.673.012[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.673.012[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.673.013[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.673.013[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.673.013[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.673.013[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.673.013[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.673.013[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.673.014[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.678.603[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   448.88 MiB
[34m0.00.678.606[0m [32mI [0mllama_memory_recurrent: size =  448.88 MiB (     1 cells,  65 layers,  1 seqs  2 rs_seq), R (f32):   16.88 MiB, S (f32):  432.00 MiB
[34m0.00.678.607[0m [33mD llama_context: enumerating backends
[0m[34m0.00.678.608[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.678.608[0m [32mI [0msched_reserve: reserving ...
[34m0.00.678.609[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.684.684[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.684.688[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.684.688[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.685.394[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.685.394[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.685.395[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.686.033[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.686.034[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.686.644[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.686.644[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.687.920[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.688.549[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.689.155[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   513.02 MiB
[34m0.00.689.156[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =    28.02 MiB
[34m0.00.689.157[0m [32mI [0msched_reserve: graph nodes  = 4328
[34m0.00.689.157[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.689.157[0m [32mI [0msched_reserve: reserve took 10.55 ms, sched copies = 1
[34m0.00.689.310[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.689.311[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 32059 + (17604 = 16386 +     704 +     513) +      -17008 |
[34m0.00.689.311[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                    710 =   682 +       0 +      28                |
[34m0.00.714.093[0m [32mI [0mcommon_params_fit_impl: context size reduced from 262144 to 214784 -> need 3017 MiB less memory in total
[34m0.00.714.095[0m [32mI [0mcommon_params_fit_impl: entire model can be fit by reducing context
[34m0.00.714.096[0m [32mI [0mcommon_fit_params: successfully fit params to free device memory
[34m0.00.714.098[0m [32mI [0mcommon_fit_params: fitting params to free memory took 0.58 seconds
[34m0.00.744.838[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.744.857[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.744.860[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.744.860[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.744.861[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.744.863[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.744.863[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.744.863[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.744.863[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.744.864[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.744.864[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.744.864[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.744.865[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.744.866[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.744.866[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.744.866[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.744.867[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.744.867[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.744.872[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.744.872[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.744.872[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.744.872[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.744.873[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.744.873[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.744.873[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.744.874[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.744.875[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.744.876[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.744.876[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.744.877[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.744.877[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.744.877[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.744.877[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.744.877[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.744.878[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.744.878[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.744.878[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.744.878[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.744.879[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.744.879[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.761.678[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.766.278[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.782.499[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.782.501[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.782.502[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.782.502[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.782.502[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.782.503[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.782.504[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.782.504[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.782.505[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.782.505[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.782.505[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.782.506[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.782.506[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.782.506[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.782.507[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.782.507[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.782.507[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.782.508[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.782.509[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.782.510[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.782.565[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32508 MiB free
[34m0.00.845.676[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.858.639[0m [32mI [0mload: 0 unused tokens
[34m0.00.858.647[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.858.647[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.858.647[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.858.648[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.858.648[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.858.649[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.858.649[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.858.649[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.858.649[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.858.650[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.858.889[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.860.085[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.860.155[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.860.329[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.862.434[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.862.761[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.865.869[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.870.158[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.871.319[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.872.211[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.872.881[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.873.760[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.882.193[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.882.195[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.882.195[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.882.195[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.882.196[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.882.196[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.882.552[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.932.053[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.932.059[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.932.059[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.932.060[0m [32mI [0mprint_info: no_alloc              = 0
[34m0.00.932.060[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.932.060[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.932.060[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.932.060[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.932.063[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.932.064[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.932.064[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.932.064[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.932.065[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.932.065[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.932.065[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.932.066[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.932.066[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.932.067[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.932.067[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.932.068[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.932.068[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.932.069[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.932.069[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.932.069[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.932.069[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.932.070[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.932.070[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.932.070[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.932.070[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.932.070[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.932.070[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.932.070[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.932.070[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.932.071[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.932.071[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.932.072[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.932.072[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.932.072[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.932.072[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.932.072[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.932.073[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.932.073[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.932.073[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.932.073[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.932.073[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.932.073[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.932.073[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.932.074[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.932.074[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.932.075[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.932.075[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.932.075[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.932.075[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.932.075[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.932.075[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.932.075[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.932.075[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.932.076[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.932.076[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.932.076[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.932.076[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.932.076[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.932.076[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.932.076[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.932.076[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.932.076[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.932.077[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.932.077[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.932.077[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.932.077[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = true, direct_io = false)
[34m0.00.932.139[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.139[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.139[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.139[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.140[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.140[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.140[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.140[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.140[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.140[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.140[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.140[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.140[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.141[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.141[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.141[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.141[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.141[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.141[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.142[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.152[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.152[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.153[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.153[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.153[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.153[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.153[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.153[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.153[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.153[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.154[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.155[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.155[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.155[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.155[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.155[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.155[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.155[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.155[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.155[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.156[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.156[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.156[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.156[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.156[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.156[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.156[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.156[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.156[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.157[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.157[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.157[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.157[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.157[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.157[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.157[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.157[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.932.190[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.932.205[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.932.208[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.932.211[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.932.214[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.932.217[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.932.220[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.932.224[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.932.227[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.932.230[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.932.233[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.932.235[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.932.238[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.932.241[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.932.244[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.932.246[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.932.249[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.932.252[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.932.255[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.932.257[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.932.260[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.932.262[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.932.265[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.932.292[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.932.295[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.932.297[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.932.300[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.932.302[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.932.305[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.932.307[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.932.309[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.932.313[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.932.315[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.932.318[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.932.320[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.932.323[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.932.326[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.932.328[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.932.331[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.932.333[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.932.336[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.932.338[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.932.341[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.932.343[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.932.346[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.932.348[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.932.351[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.932.355[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.932.357[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.932.360[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.932.365[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.932.368[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.932.370[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.932.373[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.932.375[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.932.378[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.932.380[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.932.383[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.932.386[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.932.389[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.932.392[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.932.394[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.932.397[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.932.399[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.932.402[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.932.404[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.932.407[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.932.409[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.932.411[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.932.414[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.932.416[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.932.419[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.932.421[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.932.424[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.932.426[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.932.429[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.932.431[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.932.433[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.932.436[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.932.438[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.932.441[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.932.443[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.932.445[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.932.447[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.932.450[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.932.452[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.932.455[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.932.457[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.932.460[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.932.462[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.932.465[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.932.467[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.932.470[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.932.472[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.932.475[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.932.477[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.932.480[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.932.482[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.932.485[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.932.488[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.932.491[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.932.494[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.932.496[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.932.501[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.932.504[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.932.507[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.932.509[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.932.511[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.932.514[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.932.516[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.932.519[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.932.521[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.932.524[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.932.527[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.932.529[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.932.532[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.932.534[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.932.537[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.932.539[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.932.541[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.932.544[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.932.546[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.932.549[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.932.551[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.932.554[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.932.557[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.932.559[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.932.562[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.932.564[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.932.567[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.932.569[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.932.572[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.932.574[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.932.577[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.932.579[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.932.582[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.932.584[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.932.587[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.932.590[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.932.593[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.932.595[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.932.599[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.932.602[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.932.604[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.932.607[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.932.610[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.932.612[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.932.615[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.932.617[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.932.619[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.932.622[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.932.625[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.932.628[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.932.632[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.932.639[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.932.642[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.932.648[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.932.651[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.932.654[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.932.657[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.932.659[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.932.662[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.932.665[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.932.668[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.932.670[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.932.673[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.932.676[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.932.679[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.932.681[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.932.684[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.932.686[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.932.690[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.932.692[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.932.695[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.932.697[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.932.700[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.932.703[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.932.706[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.932.708[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.932.711[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.932.714[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.932.717[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.932.719[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.932.722[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.932.725[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.932.728[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.932.730[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.932.733[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.932.736[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.932.738[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.932.741[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.932.744[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.932.746[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.932.749[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.932.752[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.932.754[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.932.757[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.932.760[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.932.762[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.932.765[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.932.767[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.932.770[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.932.772[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.932.775[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.932.777[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.932.780[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.932.784[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.932.786[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.932.790[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.932.796[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.932.798[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.932.801[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.932.804[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.932.806[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.932.809[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.932.812[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.932.815[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.932.817[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.932.820[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.932.823[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.932.826[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.932.828[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.932.831[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.932.834[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.932.836[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.932.839[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.932.842[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.932.844[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.932.847[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.932.850[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.932.853[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.932.855[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.932.858[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.932.861[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.932.863[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.932.866[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.932.868[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.932.871[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.932.874[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.932.876[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.932.879[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.932.881[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.932.884[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.932.886[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.932.889[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.932.892[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.932.894[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.932.897[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.932.900[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.932.902[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.932.905[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.932.907[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.932.910[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.932.913[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.932.915[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.932.918[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.932.920[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.932.923[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.932.926[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.932.929[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.932.932[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.932.934[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.932.940[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.932.942[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.932.945[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.932.948[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.932.950[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.932.953[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.932.955[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.932.958[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.932.961[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.932.963[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.932.966[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.932.969[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.932.971[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.932.974[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.932.976[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.932.979[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.932.982[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.932.984[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.932.987[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.932.989[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.932.992[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.932.994[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.932.997[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.933.000[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.933.002[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.933.005[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.933.008[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.933.011[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.933.013[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.933.016[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.933.018[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.933.021[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.933.023[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.933.026[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.933.028[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.933.031[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.933.034[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.933.036[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.933.039[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.933.042[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.933.044[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.933.046[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.933.049[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.933.052[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.933.054[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.933.057[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.933.059[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.933.062[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.933.064[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.933.067[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.933.071[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.933.073[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.933.076[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.933.081[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.933.084[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.933.087[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.933.089[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.933.092[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.933.094[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.933.097[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.933.100[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.933.103[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.933.105[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.933.108[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.933.110[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.933.113[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.933.115[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.933.118[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.933.121[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.933.123[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.933.126[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.933.128[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.933.131[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.933.133[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.933.136[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.933.138[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.933.141[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.933.144[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.933.147[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.933.149[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.933.152[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.933.155[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.933.157[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.933.160[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.933.163[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.933.165[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.933.168[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.933.170[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.933.173[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.933.176[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.933.178[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.933.181[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.933.183[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.933.186[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.933.188[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.933.191[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.933.194[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.933.196[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.933.199[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.933.201[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.933.204[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.933.206[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.933.209[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.933.213[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.933.216[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.933.218[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.933.224[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.933.227[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.933.230[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.933.232[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.933.235[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.933.238[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.933.240[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.933.243[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.933.245[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.933.248[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.933.251[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.933.254[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.933.257[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.933.259[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.933.262[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.933.264[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.933.267[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.933.270[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.933.272[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.933.275[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.933.277[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.933.280[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.933.283[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.933.286[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.933.289[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.933.291[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.933.294[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.933.297[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.933.299[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.933.302[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.933.305[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.933.308[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.933.310[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.933.313[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.933.316[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.933.319[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.933.321[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.933.324[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.933.327[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.933.330[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.933.332[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.933.335[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.933.338[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.933.340[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.933.343[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.933.346[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.933.348[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.933.351[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.933.354[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.933.356[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.933.360[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.933.363[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.933.366[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.933.372[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.933.375[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.933.377[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.933.380[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.933.383[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.933.385[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.933.388[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.933.391[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.933.394[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.933.397[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.933.400[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.933.402[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.933.405[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.933.408[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.933.410[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.933.413[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.933.416[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.933.419[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.933.421[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.933.424[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.933.427[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.933.429[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.933.432[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.933.435[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.933.438[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.933.441[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.933.443[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.933.446[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.933.449[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.933.451[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.933.454[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.933.457[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.933.459[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.933.462[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.933.465[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.933.468[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.933.470[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.933.473[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.933.476[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.933.479[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.933.481[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.933.484[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.933.487[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.933.489[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.933.492[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.933.495[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.933.497[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.933.500[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.933.503[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.933.505[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.933.509[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.933.512[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.933.515[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.933.521[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.933.523[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.933.526[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.933.529[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.933.532[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.933.535[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.933.538[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.933.540[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.933.543[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.933.546[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.933.549[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.933.551[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.933.554[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.933.557[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.933.559[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.933.562[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.933.565[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.933.567[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.933.570[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.933.573[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.933.576[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.933.578[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.933.581[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.933.584[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.933.587[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.933.589[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.933.592[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.933.595[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.933.598[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.933.600[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.933.603[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.933.606[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.933.608[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.933.611[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.933.614[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.933.617[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.933.620[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.933.623[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.933.625[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.933.628[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.933.631[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.933.637[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.933.640[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.933.643[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.933.646[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.933.649[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.933.651[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.933.654[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.933.657[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.933.660[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.933.664[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.933.667[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.933.670[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.933.677[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.933.680[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.933.683[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.933.686[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.933.689[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.933.691[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.933.694[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.933.697[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.933.700[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.933.703[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.933.706[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.933.709[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.933.712[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.933.715[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.933.718[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.933.721[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.933.724[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.933.727[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.933.730[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.933.733[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.933.736[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.933.739[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.933.741[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.933.744[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.933.747[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.933.750[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.933.753[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.933.756[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.933.759[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.933.762[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.933.765[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.933.768[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.933.770[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.933.773[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.933.776[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.933.779[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.933.782[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.933.785[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.933.788[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.933.791[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.933.794[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.933.797[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.933.800[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.933.803[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.933.806[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.933.809[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.933.811[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.933.814[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.933.817[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.933.820[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.933.825[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.933.827[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.933.830[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.933.837[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.933.840[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.933.843[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.933.846[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.933.849[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.933.852[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.933.855[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.933.859[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.933.862[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.933.865[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.933.868[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.933.871[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.933.874[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.933.876[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.933.879[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.933.883[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.933.886[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.933.889[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.933.893[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.933.896[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.933.899[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.933.902[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.933.905[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.933.908[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.933.911[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.933.914[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.933.917[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.933.920[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.933.923[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.933.926[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.933.929[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.933.932[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.933.935[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.933.938[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.933.941[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.933.944[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.933.947[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.933.950[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.933.953[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.933.956[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.933.959[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.933.962[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.933.965[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.933.968[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.933.971[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.933.973[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.933.976[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.933.979[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.933.982[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.933.985[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.933.989[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.933.993[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.933.996[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.934.002[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.934.005[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.934.008[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.934.011[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.934.013[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.934.016[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.934.019[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.934.022[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.934.025[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.934.029[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.934.032[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.934.035[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.934.038[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.934.041[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.934.043[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.934.046[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.934.049[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.934.052[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.934.055[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.934.058[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.934.061[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.934.065[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.934.068[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.934.070[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.934.073[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.934.076[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.934.079[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.934.082[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.934.085[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.934.088[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.934.091[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.934.094[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.934.097[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.934.100[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.934.103[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.934.106[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.934.109[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.934.112[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.934.115[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.934.118[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.934.121[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.934.124[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.934.127[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.934.131[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.934.133[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.934.136[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.934.139[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.934.142[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.934.145[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.934.148[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.934.152[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.934.155[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.934.158[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.934.164[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.934.168[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.934.171[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.934.174[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.934.176[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.934.179[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.934.183[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.934.186[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.934.189[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.934.191[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.934.194[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.934.198[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.934.201[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.934.204[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.934.207[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.934.210[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.934.213[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.934.216[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.934.219[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.934.222[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.934.225[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.934.228[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.934.231[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.934.235[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.934.238[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.934.241[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.934.244[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.934.247[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.934.250[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.934.253[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.934.256[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.934.259[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.934.262[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.934.265[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.934.269[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.934.272[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.934.275[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.934.278[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.934.281[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.934.284[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.934.287[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.934.290[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.934.293[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.934.296[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.934.299[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.934.303[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.934.306[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.934.309[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.934.313[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.934.316[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.934.320[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.934.323[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.934.326[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.934.333[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.934.336[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.934.339[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.934.342[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.934.349[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.934.352[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.934.355[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.934.358[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.934.361[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.934.364[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.934.367[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.934.371[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.934.374[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.934.377[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.934.380[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.934.384[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.934.387[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.934.390[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.934.393[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.934.396[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.934.399[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.934.402[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.934.406[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.934.409[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.934.412[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.934.415[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.934.419[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.934.422[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.934.425[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.934.429[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.934.432[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.934.435[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.934.438[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.934.441[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.934.444[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.934.447[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.934.450[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.934.454[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.934.457[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.934.460[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.934.463[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.934.466[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.934.469[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.934.472[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.934.475[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.934.478[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.934.481[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.934.484[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.934.488[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.934.491[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.934.495[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.934.498[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.934.502[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.934.509[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.934.512[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.934.515[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.934.518[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.934.521[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.934.524[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.934.528[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.934.531[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.934.535[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.934.538[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.934.541[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.934.544[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.934.547[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.934.550[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.934.553[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.934.556[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.934.559[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.934.563[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.934.566[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.934.569[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.934.573[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.934.576[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.934.579[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.934.582[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.934.586[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.934.589[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.934.592[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.934.596[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.934.600[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.934.603[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.934.606[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.934.609[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.934.612[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.934.615[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.934.618[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.934.622[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.934.625[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.934.628[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.934.631[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.934.637[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.934.641[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.934.644[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.934.647[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.934.650[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.934.653[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.934.657[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.934.660[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.934.663[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.934.666[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.934.670[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.934.674[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.934.679[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.934.682[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.934.690[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.934.693[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.934.696[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.934.700[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.934.703[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.934.707[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.934.710[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.934.714[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.934.720[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.934.724[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.934.728[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.934.736[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.934.739[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.934.743[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.934.747[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.934.750[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.934.754[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.934.759[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.934.762[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.934.766[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.934.774[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.935.836[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.05.374.321[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.05.374.325[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.05.374.325[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.05.374.504[0m [32mI [0mload_tensors:   CPU_Mapped model buffer size =   682.03 MiB
[34m0.05.374.506[0m [32mI [0mload_tensors:        SYCL0 model buffer size = 16386.94 MiB
.............................................................................................
[34m0.12.095.893[0m [32mI [0mcommon_init_result: added <|endoftext|> logit bias = -inf
[34m0.12.095.895[0m [32mI [0mcommon_init_result: added <|im_end|> logit bias = -inf
[34m0.12.095.895[0m [32mI [0mcommon_init_result: added <|fim_pad|> logit bias = -inf
[34m0.12.095.895[0m [32mI [0mcommon_init_result: added <|repo_name|> logit bias = -inf
[34m0.12.095.895[0m [32mI [0mcommon_init_result: added <|file_sep|> logit bias = -inf
[34m0.12.096.673[0m [32mI [0mllama_context: constructing llama_context
[34m0.12.096.675[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.12.096.676[0m [32mI [0mllama_context: n_ctx         = 214784
[34m0.12.096.676[0m [32mI [0mllama_context: n_ctx_seq     = 214784
[34m0.12.096.676[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.12.096.676[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.12.096.676[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.12.096.677[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.12.096.677[0m [32mI [0mllama_context: kv_unified    = false
[34m0.12.096.678[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.12.096.679[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.12.096.679[0m [32mI [0mllama_context: n_rs_seq      = 2
[34m0.12.096.679[0m [35mW llama_context: n_ctx_seq (214784) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.12.096.681[0m [32mI [0m[MTP-DIAG] ggml_backend_sycl_init(device=0) - backend #3 created
[34m0.12.096.803[0m [33mD set_abort_callback: call
[0m[34m0.12.096.959[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.12.098.389[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.12.098.390[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.12.098.390[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.12.098.392[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.12.098.398[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.12.098.398[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.12.098.398[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.12.098.398[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.12.098.399[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.12.098.399[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.12.098.399[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.12.098.399[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.12.098.401[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.12.098.401[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.12.098.401[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.12.098.401[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.12.098.402[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.12.098.402[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.12.098.402[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.12.098.402[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.12.098.403[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.12.098.403[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.12.098.403[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.12.098.403[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.12.098.404[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.12.098.404[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.12.098.404[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.12.098.404[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.12.098.404[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.12.098.405[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.12.098.405[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.12.098.405[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.12.098.406[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.12.098.406[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.12.098.406[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.12.098.407[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.12.098.407[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.12.098.407[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.12.098.407[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.12.098.407[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.12.098.408[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.12.098.408[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.12.098.408[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.12.098.408[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.12.098.408[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.12.098.409[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.12.098.409[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.12.098.409[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.12.098.409[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.12.098.410[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.12.098.410[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.12.098.410[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.12.098.411[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.12.098.411[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.12.098.411[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.12.098.411[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.12.098.412[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.12.098.412[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.12.098.412[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.12.098.412[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.12.098.413[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.12.098.413[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.12.098.413[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.12.098.413[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.12.098.413[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.12.100.278[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size = 13424.00 MiB
[34m0.12.198.193[0m [32mI [0mllama_kv_cache: size = 13424.00 MiB (214784 cells,  16 layers,  1/1 seqs), K (f16): 6712.00 MiB, V (f16): 6712.00 MiB
[34m0.12.198.195[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.12.198.195[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.12.198.198[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.12.198.200[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.12.198.200[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.12.198.201[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.12.198.201[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.12.198.201[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.12.198.201[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.12.198.202[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.12.198.202[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.12.198.202[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.12.198.202[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.12.198.203[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.12.198.203[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.12.198.203[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.12.198.203[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.12.198.204[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.12.198.204[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.12.198.204[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.12.198.204[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.12.198.204[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.12.198.205[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.12.198.205[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.12.198.205[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.12.198.205[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.12.198.206[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.12.198.206[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.12.198.206[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.12.198.206[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.12.198.207[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.12.198.207[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.12.198.207[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.12.198.207[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.12.198.207[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.12.198.207[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.12.198.208[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.12.198.208[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.12.198.208[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.12.198.209[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.12.198.209[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.12.198.209[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.12.198.209[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.12.198.210[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.12.198.210[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.12.198.210[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.12.198.210[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.12.198.210[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.12.198.211[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.12.198.211[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.12.198.211[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.12.198.211[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.12.198.211[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.12.198.212[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.12.198.212[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.12.198.212[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.12.198.221[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.12.198.222[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.12.198.223[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.12.198.223[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.12.198.223[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.12.198.223[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.12.198.223[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.12.198.224[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.12.198.224[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.12.198.224[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.12.198.224[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.12.201.730[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   448.88 MiB
[34m0.12.201.734[0m [32mI [0mllama_memory_recurrent: size =  448.88 MiB (     1 cells,  65 layers,  1 seqs  2 rs_seq), R (f32):   16.88 MiB, S (f32):  432.00 MiB
[34m0.12.201.736[0m [33mD llama_context: enumerating backends
[0m[34m0.12.201.738[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.12.201.738[0m [32mI [0msched_reserve: reserving ...
[34m0.12.201.740[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.12.203.753[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.12.203.820[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.12.203.821[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.12.204.885[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.12.204.887[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.12.204.887[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.12.205.490[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.12.205.491[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.12.206.084[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.12.206.086[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.12.207.230[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.12.208.173[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.12.209.056[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   685.27 MiB
[34m0.12.209.058[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   439.52 MiB
[34m0.12.209.058[0m [32mI [0msched_reserve: graph nodes  = 4328
[34m0.12.209.058[0m [32mI [0msched_reserve: graph splits = 2
[34m0.12.209.059[0m [32mI [0msched_reserve: reserve took 7.32 ms, sched copies = 1
[34m0.12.209.143[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.209.144[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.209.145[0m [32mI [0mcommon_init_from_params: warming up the model with an empty run - please wait ... (--no-warmup to disable)
[34m0.12.209.146[0m [33mD set_warmup: value = 1
[0m[34m0.12.209.181[0m [32mI [0m[MTP-DIAG] [??] graph REBUILD (ubatch.n_tokens=2, n_outputs=1)
[34m0.12.209.532[0m [32mI [0m[MTP-DIAG] [??] graph build time: 0.347 ms
[34m0.12.209.956[0m [32mI [0m[MTP-DIAG] [??] graph alloc time: 0.422 ms
[34m0.12.210.035[0m [32mI [0m[MTP-DIAG] [??] graph set inputs time: 0.076 ms, reused=0
[34m0.12.224.198[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.224.199[0m [32mI [0m[MTP-DIAG] SYCL graph_compute: use_sycl_graph=0, g_ggml_sycl_disable_graph=0
[34m0.12.588.098[0m [32mI [0m[MTP-DIAG] [??] graph compute time: 378.057 ms
[34m0.12.744.108[0m [32mI [0m[MTP-DIAG] decode D2H: total=156.005 ms, logits=156.004 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.755.599[0m [33mD set_warmup: value = 0
[0m[34m0.12.758.602[0m [32mI [0msrv    load_model: creating MTP draft context against the target model '/home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf'
[34m0.12.758.621[0m [32mI [0mllama_context: constructing llama_context
[34m0.12.758.621[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.12.758.621[0m [32mI [0mllama_context: n_ctx         = 262144
[34m0.12.758.621[0m [32mI [0mllama_context: n_ctx_seq     = 262144
[34m0.12.758.622[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.12.758.622[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.12.758.622[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.12.758.622[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.12.758.623[0m [32mI [0mllama_context: kv_unified    = false
[34m0.12.758.641[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.12.758.641[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.12.758.641[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.12.758.643[0m [32mI [0m[MTP-DIAG] ggml_backend_sycl_init(device=0) - backend #4 created
[34m0.12.758.648[0m [33mD set_abort_callback: call
[0m[34m0.12.758.690[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.12.760.803[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.12.760.804[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.12.760.805[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.12.760.805[0m [33mD llama_kv_cache: layer   3: filtered
[0m[34m0.12.760.805[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.12.760.805[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.12.760.805[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.12.760.805[0m [33mD llama_kv_cache: layer   7: filtered
[0m[34m0.12.760.805[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer  11: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer  15: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.12.760.806[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  19: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  23: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  27: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.12.760.807[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  31: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  35: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.12.760.808[0m [33mD llama_kv_cache: layer  39: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  43: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  47: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.12.760.809[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  51: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  55: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  59: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.12.760.810[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.12.760.811[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.12.760.811[0m [33mD llama_kv_cache: layer  63: filtered
[0m[34m0.12.760.812[0m [33mD llama_kv_cache: layer  64: dev = SYCL0
[0m[34m0.12.760.998[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =  1024.00 MiB
[34m0.12.768.453[0m [32mI [0mllama_kv_cache: size = 1024.00 MiB (262144 cells,   1 layers,  1/1 seqs), K (f16):  512.00 MiB, V (f16):  512.00 MiB
[34m0.12.768.455[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.12.768.455[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.12.768.456[0m [33mD llama_context: enumerating backends
[0m[34m0.12.768.457[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.12.768.458[0m [32mI [0msched_reserve: reserving ...
[34m0.12.768.458[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.12.774.135[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.12.774.138[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.12.774.139[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.12.774.200[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.12.774.200[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.12.774.200[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.12.774.245[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.12.774.246[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.12.774.285[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.12.774.286[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.12.774.521[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.12.774.572[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.12.774.612[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   824.02 MiB
[34m0.12.774.613[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.12.774.614[0m [32mI [0msched_reserve: graph nodes  = 51
[34m0.12.774.614[0m [32mI [0msched_reserve: graph splits = 2
[34m0.12.774.614[0m [32mI [0msched_reserve: reserve took 6.16 ms, sched copies = 1
[34m0.15.409.212[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=2, n_outputs=1)
[34m0.15.409.820[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.219 ms
[34m0.15.410.312[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.487 ms
[34m0.15.410.418[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.102 ms, reused=0
[34m0.15.412.320[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.415.643[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 5.207 ms
[34m0.18.364.666[0m [32mI [0m[MTP-DIAG] decode D2H: total=2947.994 ms, logits=2947.949 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.18.379.851[0m [32mI [0msrv    load_model: initializing slots, n_slots = 1
[34m0.19.277.760[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 1)
[34m0.19.277.982[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.217 ms, reused=1
[34m0.19.402.658[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.19.435.464[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 157.477 ms
[34m0.19.584.882[0m [32mI [0m[MTP-DIAG] decode D2H: total=149.413 ms, logits=149.372 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.19.584.887[0m [32mI [0mcommon_context_can_seq_rm: the context supports bounded partial sequence removal
[34m0.19.596.800[0m [32mI [0mcommon_speculative_impl_draft_mtp: adding speculative implementation 'draft-mtp'
[34m0.19.596.802[0m [32mI [0mcommon_speculative_impl_draft_mtp: - n_max=2, n_min=0, p_min=0.00, n_embd=5120, backend_sampling=1
[34m0.19.596.803[0m [32mI [0mcommon_speculative_impl_draft_mtp: - gpu_layers=-1, cache_k=f16, cache_v=f16, ctx_tgt=yes, ctx_dft=yes, devices=[default]
[34m0.19.598.291[0m [33mD set_sampler: seq_id = 0, sampler = 0x446c57d0
[0m[34m0.19.598.626[0m [35mW llama_sampler_backend_support: device 'SYCL0' does not have support for op GET_ROWS needed for sampler 'top-k'
[0m[34m0.19.598.628[0m [33mD set_embeddings_pre_norm: value = 1, masked = 0
[0m[34m0.19.598.676[0m [33mD set_embeddings_pre_norm: value = 1, masked = 1
[0m[34m0.19.599.072[0m [32mI [0msrv    load_model: speculative decoding context initialized
[34m0.19.599.073[0m [32mI [0mslot   load_model: id  0 | task -1 | new slot, n_ctx = 214784
[34m0.19.599.074[0m [33mD slot        reset: id  0 | task -1 | 
[0m[34m0.19.599.635[0m [32mI [0msrv    load_model: prompt cache is enabled, size limit: 8192 MiB
[34m0.19.599.636[0m [32mI [0msrv    load_model: use `--cache-ram 0` to disable the prompt cache
[34m0.19.599.636[0m [32mI [0msrv    load_model: for more info see https://github.com/ggml-org/llama.cpp/pull/16391
[34m0.19.599.955[0m [35mW srv          init: --cache-idle-slots requires --kv-unified, disabling
[0m[34m0.19.606.544[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.19.606.656[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.19.606.657[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.19.608.708[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.19.610.049[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.19.611.800[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.19.612.628[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.19.615.661[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.19.616.476[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.19.616.476[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.19.616.477[0m [33mD reasoning_start: '<think>
'
[0m[34m0.19.616.477[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.19.616.477[0m [33mD content_mode: PLAIN
[0m[34m0.19.616.477[0m [33mD content_start: ''
[0m[34m0.19.616.477[0m [33mD content_end: ''
[0m[34m0.19.616.477[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.19.616.477[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.19.616.478[0m [33mD supports_tools: true
[0m[34m0.19.616.478[0m [33mD supports_parallel_calls: true
[0m[34m0.19.616.478[0m [33mD tool_section_start: ''
[0m[34m0.19.616.478[0m [33mD tool_section_end: ''
[0m[34m0.19.616.478[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.19.616.529[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.19.616.529[0m [33mD func_name_prefix: '<function='
[0m[34m0.19.616.529[0m [33mD func_name_suffix: '>
'
[0m[34m0.19.616.529[0m [33mD func_close: '</function>
'
[0m[34m0.19.616.529[0m [33mD call_id_prefix: ''
[0m[34m0.19.616.529[0m [33mD call_id_suffix: ''
[0m[34m0.19.616.530[0m [33mD call_id_pos: 'NONE'
[0m[34m0.19.616.530[0m [33mD args_start: ''
[0m[34m0.19.616.530[0m [33mD args_end: ''
[0m[34m0.19.616.530[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.19.616.530[0m [33mD arg_name_suffix: '>
'
[0m[34m0.19.616.530[0m [33mD arg_value_prefix: ''
[0m[34m0.19.616.530[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.19.616.530[0m [33mD name_field: 'name'
[0m[34m0.19.616.530[0m [33mD args_field: 'arguments'
[0m[34m0.19.616.531[0m [33mD id_field: ''
[0m[34m0.19.616.531[0m [33mD gen_id_field: ''
[0m[34m0.19.616.531[0m [33mD parameter_order: ''
[0m[34m0.19.616.531[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.19.617.977[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Epsilon, Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.19.617.981[0m [32mI [0minit: chat template, example_format: '<|im_start|>system
You are a helpful assistant<|im_end|>
<|im_start|>user
Hello<|im_end|>
<|im_start|>assistant
Hi there<|im_end|>
<|im_start|>user
How are you?<|im_end|>
<|im_start|>assistant
<think>
'
[34m0.19.617.999[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.19.618.000[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.19.618.000[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.19.619.470[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.19.620.700[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.19.622.322[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.19.623.148[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.19.626.211[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.19.627.056[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.19.627.115[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.19.627.115[0m [33mD reasoning_start: '<think>
'
[0m[34m0.19.627.115[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.19.627.115[0m [33mD content_mode: PLAIN
[0m[34m0.19.627.115[0m [33mD content_start: ''
[0m[34m0.19.627.159[0m [33mD content_end: ''
[0m[34m0.19.627.165[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.19.627.165[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.19.627.165[0m [33mD supports_tools: true
[0m[34m0.19.627.165[0m [33mD supports_parallel_calls: true
[0m[34m0.19.627.165[0m [33mD tool_section_start: ''
[0m[34m0.19.627.165[0m [33mD tool_section_end: ''
[0m[34m0.19.627.166[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.19.627.166[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.19.627.166[0m [33mD func_name_prefix: '<function='
[0m[34m0.19.627.169[0m [33mD func_name_suffix: '>
'
[0m[34m0.19.627.170[0m [33mD func_close: '</function>
'
[0m[34m0.19.627.170[0m [33mD call_id_prefix: ''
[0m[34m0.19.627.170[0m [33mD call_id_suffix: ''
[0m[34m0.19.627.170[0m [33mD call_id_pos: 'NONE'
[0m[34m0.19.627.170[0m [33mD args_start: ''
[0m[34m0.19.627.170[0m [33mD args_end: ''
[0m[34m0.19.627.170[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.19.627.171[0m [33mD arg_name_suffix: '>
'
[0m[34m0.19.627.171[0m [33mD arg_value_prefix: ''
[0m[34m0.19.627.171[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.19.627.171[0m [33mD name_field: 'name'
[0m[34m0.19.627.171[0m [33mD args_field: 'arguments'
[0m[34m0.19.627.171[0m [33mD id_field: ''
[0m[34m0.19.627.171[0m [33mD gen_id_field: ''
[0m[34m0.19.627.215[0m [33mD parameter_order: ''
[0m[34m0.19.627.216[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.19.627.795[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.19.627.798[0m [32mI [0msrv          init: init: chat template, thinking = 1
[34m0.19.628.656[0m [33mD que    start_loop: processing new tasks
[0m[34m0.19.628.982[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.19.628.982[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.19.628.982[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.19.630.628[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.19.631.972[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.19.633.747[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.19.634.589[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.19.637.720[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.19.638.558[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.19.638.559[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.19.638.559[0m [33mD reasoning_start: '<think>
'
[0m[34m0.19.638.559[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.19.638.560[0m [33mD content_mode: PLAIN
[0m[34m0.19.638.560[0m [33mD content_start: ''
[0m[34m0.19.638.652[0m [33mD content_end: ''
[0m[34m0.19.638.652[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.19.638.652[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.19.638.652[0m [33mD supports_tools: true
[0m[34m0.19.638.652[0m [33mD supports_parallel_calls: true
[0m[34m0.19.638.652[0m [33mD tool_section_start: ''
[0m[34m0.19.638.652[0m [33mD tool_section_end: ''
[0m[34m0.19.638.652[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.19.638.652[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.19.638.653[0m [33mD func_name_prefix: '<function='
[0m[34m0.19.638.653[0m [33mD func_name_suffix: '>
'
[0m[34m0.19.638.653[0m [33mD func_close: '</function>
'
[0m[34m0.19.638.653[0m [33mD call_id_prefix: ''
[0m[34m0.19.638.653[0m [33mD call_id_suffix: ''
[0m[34m0.19.638.653[0m [33mD call_id_pos: 'NONE'
[0m[34m0.19.638.653[0m [33mD args_start: ''
[0m[34m0.19.638.709[0m [33mD args_end: ''
[0m[34m0.19.638.710[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.19.638.710[0m [33mD arg_name_suffix: '>
'
[0m[34m0.19.638.710[0m [33mD arg_value_prefix: ''
[0m[34m0.19.638.710[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.19.638.710[0m [33mD name_field: 'name'
[0m[34m0.19.638.710[0m [33mD args_field: 'arguments'
[0m[34m0.19.638.710[0m [33mD id_field: ''
[0m[34m0.19.638.710[0m [33mD gen_id_field: ''
[0m[34m0.19.638.710[0m [33mD parameter_order: ''
[0m[34m0.19.638.710[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.19.639.270[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.19.639.290[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.19.639.290[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.19.639.311[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.19.640.827[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.19.642.132[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.19.643.832[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.19.644.667[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.19.647.759[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.19.648.644[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.19.648.645[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.19.648.645[0m [33mD reasoning_start: '<think>
'
[0m[34m0.19.648.702[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.19.648.703[0m [33mD content_mode: PLAIN
[0m[34m0.19.648.703[0m [33mD content_start: ''
[0m[34m0.19.648.703[0m [33mD content_end: ''
[0m[34m0.19.648.703[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.19.648.703[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.19.648.703[0m [33mD supports_tools: true
[0m[34m0.19.648.730[0m [33mD supports_parallel_calls: true
[0m[34m0.19.648.731[0m [33mD tool_section_start: ''
[0m[34m0.19.648.732[0m [33mD tool_section_end: ''
[0m[34m0.19.648.732[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.19.648.732[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.19.648.732[0m [33mD func_name_prefix: '<function='
[0m[34m0.19.648.732[0m [33mD func_name_suffix: '>
'
[0m[34m0.19.648.732[0m [33mD func_close: '</function>
'
[0m[34m0.19.648.732[0m [33mD call_id_prefix: ''
[0m[34m0.19.648.732[0m [33mD call_id_suffix: ''
[0m[34m0.19.648.732[0m [33mD call_id_pos: 'NONE'
[0m[34m0.19.648.732[0m [33mD args_start: ''
[0m[34m0.19.648.733[0m [33mD args_end: ''
[0m[34m0.19.648.733[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.19.648.733[0m [33mD arg_name_suffix: '>
'
[0m[34m0.19.648.734[0m [33mD arg_value_prefix: ''
[0m[34m0.19.648.734[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.19.648.734[0m [33mD name_field: 'name'
[0m[34m0.19.648.734[0m [33mD args_field: 'arguments'
[0m[34m0.19.648.734[0m [33mD id_field: ''
[0m[34m0.19.648.734[0m [33mD gen_id_field: ''
[0m[34m0.19.648.734[0m [33mD parameter_order: ''
[0m[34m0.19.648.734[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.19.649.314[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.19.649.637[0m [33mD res  add_waiting_: add task 0 to waiting list. current waiting = 0 (before add)
[0m[34m0.19.649.639[0m [33mD que          post: new task, id = 0, front = 0
[0m[34m0.19.663.540[0m [32mI [0mslot get_availabl: id  0 | task -1 | selected slot by LRU, t_last = -1
[34m0.19.663.542[0m [32mI [0msrv  get_availabl: updating prompt cache
[34m0.19.663.645[0m [32mI [0msrv          load:  - looking for better prompt, base f_keep = -1.000, sim = 0.000
[34m0.19.663.649[0m [32mI [0msrv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 214784 tokens, 8589934592 est)
[34m0.19.663.652[0m [32mI [0msrv  get_availabl: prompt cache update took 0.11 ms
[34m0.19.663.743[0m [33mD slot launch_slot_: id  0 | task -1 | launching slot : {"id":0,"n_ctx":214784,"speculative":true,"is_processing":false}
[0m[34m0.19.663.762[0m [33mD common_sampler_init: prefill token: 248045 = <|im_start|>
[0m[34m0.19.663.851[0m [33mD common_sampler_init: prefill token: 74455 = assistant
[0m[34m0.19.663.941[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.19.663.943[0m [33mD common_sampler_init: prefill token: 248068 = <think>
[0m[34m0.19.663.943[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.19.663.960[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler chain: logits -> ?penalties -> ?dry -> ?top-n-sigma -> top-k -> ?typical -> top-p -> min-p -> ?xtc -> temp-ext -> dist 
[34m0.19.663.967[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler params: 
	repeat_last_n = 64, repeat_penalty = 1.000, frequency_penalty = 0.000, presence_penalty = 0.000
	dry_multiplier = 0.000, dry_base = 1.750, dry_allowed_length = 2, dry_penalty_last_n = -1
	top_k = 40, top_p = 0.950, min_p = 0.050, xtc_probability = 0.000, xtc_threshold = 0.100, typical_p = 1.000, top_n_sigma = -1.000, temp = 0.800
	mirostat = 0, mirostat_lr = 0.100, mirostat_ent = 5.000, adaptive_target = -1.000, adaptive_decay = 0.900
[34m0.19.663.970[0m [32mI [0mslot launch_slot_: id  0 | task 0 | processing task, is_child = 0
[34m0.19.663.971[0m [33mD que    start_loop: update slots
[0m[34m0.19.663.972[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.19.663.973[0m [33mD que          post: new task, id = 1, front = 0
[0m[34m0.19.663.979[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.001 ms
[34m0.19.664.032[0m [32mI [0mslot update_slots: id  0 | task 0 | new prompt, n_ctx_slot = 214784, n_keep = 0, task.n_tokens = 18
[34m0.19.664.037[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
[34m0.19.664.493[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = -1, pos_max = -1
[0m[34m0.19.664.495[0m [33mD srv  update_slots: decoding batch, n_tokens = 14
[0m[34m0.19.664.497[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.19.664.497[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.19.664.499[0m [33mD set_embeddings: value = 0
[0m[34m0.19.664.555[0m [33mD output_reserve: reallocating output buffer from size 0.95 MiB to 40.95 MiB
[0m[34m0.19.680.695[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=14, n_outputs=0)
[34m0.19.686.966[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 5.273 ms
[34m0.19.691.918[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 4.947 ms
[34m0.19.691.937[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.015 ms, reused=1
[34m0.19.696.374[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.20.125.660[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 433.718 ms
[34m0.20.403.653[0m [32mI [0m[MTP-DIAG] decode D2H: total=277.987 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=277.986 ms
[34m0.20.406.672[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 739.159 ms (n_tokens=14)
[34m0.20.407.187[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.509 ms
[34m0.20.407.297[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.104 ms (260.000 KiB)
[0m[34m0.20.407.661[0m [32mI [0msched_reserve: reserving ...
[34m0.20.407.663[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.20.413.285[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.20.413.288[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.20.413.289[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.20.413.583[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.20.413.646[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.20.413.691[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   990.95 MiB
[34m0.20.413.691[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.20.413.691[0m [32mI [0msched_reserve: graph nodes  = 53
[34m0.20.413.691[0m [32mI [0msched_reserve: graph splits = 2
[34m0.20.413.692[0m [32mI [0msched_reserve: reserve took 6.03 ms, sched copies = 1
[34m0.20.413.736[0m [33mD output_reserve: reallocating output buffer from size 0.95 MiB to 3.81 MiB
[0m[34m0.20.414.715[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=14, n_outputs=0)
[34m0.20.414.730[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.012 ms
[34m0.20.414.742[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.011 ms
[34m0.20.414.831[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.087 ms, reused=0
[34m0.20.421.907[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.21.855.923[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1441.082 ms
[34m0.21.855.932[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.001 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.21.858.760[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1451.454 ms (n_tokens=14)
[0m[34m0.24.093.147[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/13: 2234.027 ms
[0m[34m0.24.093.404[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/13: 0.074 ms
[0m[34m0.24.093.413[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/13: 0.000 ms
[0m[34m0.24.093.418[0m [33mD [MTP-DIAG] verify embd read seq=0 row=3/13: 0.000 ms
[0m[34m0.24.093.464[0m [33mD [MTP-DIAG] verify embd read seq=0 row=4/13: 0.000 ms
[0m[34m0.24.093.513[0m [33mD [MTP-DIAG] verify embd read seq=0 row=5/13: 0.000 ms
[0m[34m0.24.093.584[0m [33mD [MTP-DIAG] verify embd read seq=0 row=6/13: 0.001 ms
[0m[34m0.24.093.629[0m [33mD [MTP-DIAG] verify embd read seq=0 row=7/13: 0.000 ms
[0m[34m0.24.093.641[0m [33mD [MTP-DIAG] verify embd read seq=0 row=8/13: 0.001 ms
[0m[34m0.24.093.689[0m [33mD [MTP-DIAG] verify embd read seq=0 row=9/13: 0.001 ms
[0m[34m0.24.093.701[0m [33mD [MTP-DIAG] verify embd read seq=0 row=10/13: 0.000 ms
[0m[34m0.24.093.757[0m [33mD [MTP-DIAG] verify embd read seq=0 row=11/13: 0.001 ms
[0m[34m0.24.093.803[0m [33mD [MTP-DIAG] verify embd read seq=0 row=12/13: 0.001 ms
[0m[34m0.24.093.816[0m [33mD [MTP-DIAG] verify embd read seq=0 row=13/13: 0.001 ms
[0m[34m0.24.094.123[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 3686.881 ms
[34m0.24.094.210[0m [33mD srv  update_slots: run slots completed
[0m[34m0.24.094.254[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.24.094.255[0m [33mD que    start_loop: processing new tasks
[0m[34m0.24.094.421[0m [33mD que    start_loop: processing task, id = 1
[0m[34m0.24.094.628[0m [33mD que    start_loop: update slots
[0m[34m0.24.094.629[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.24.094.673[0m [33mD que          post: new task, id = 2, front = 0
[0m[34m0.24.095.459[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.166 ms
[34m0.24.095.462[0m [32mI [0mslot print_timing: id  0 | task 0 | prompt processing, n_tokens =     14, progress = 0.78, t =   4.43 s / 3.16 tokens per second
[34m0.24.095.464[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 14, memory_seq_rm [14, end)
[34m0.24.100.870[0m [32mI [0mslot init_sampler: id  0 | task 0 | init sampler, took 0.32 ms, tokens: text = 18, total = 18
[34m0.24.100.874[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = 13, pos_max = 13
[0m[34m0.24.100.874[0m [33mD srv  update_slots: decoding batch, n_tokens = 4
[0m[34m0.24.100.974[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.24.100.975[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.24.101.018[0m [33mD set_embeddings: value = 0
[0m[34m0.24.103.218[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=4, n_outputs=1)
[34m0.24.117.409[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 13.322 ms
[34m0.24.121.589[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 4.179 ms
[34m0.24.121.789[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.198 ms, reused=1
[34m0.24.125.982[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.24.156.174[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 34.381 ms
[34m0.25.286.960[0m [32mI [0m[MTP-DIAG] decode D2H: total=1130.777 ms, logits=1130.737 ms (1 outputs x 248320 vocab), pre_norm=0.039 ms
[34m0.25.286.991[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1185.971 ms (n_tokens=4)
[34m0.25.287.003[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.011 ms
[34m0.25.290.284[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.181 ms (60.000 KiB)
[0m[34m0.25.291.228[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=4, n_outputs=0)
[34m0.25.292.247[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.360 ms
[34m0.25.292.517[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.269 ms
[34m0.25.292.542[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.024 ms, reused=0
[34m0.26.714.182[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.26.717.475[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1424.929 ms
[34m0.26.717.480[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.26.717.483[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1427.190 ms (n_tokens=4)
[0m[34m0.28.403.564[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/3: 1686.074 ms
[0m[34m0.28.403.576[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/3: 0.006 ms
[0m[34m0.28.403.584[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/3: 0.000 ms
[0m[34m0.28.403.586[0m [33mD [MTP-DIAG] verify embd read seq=0 row=3/3: 0.000 ms
[0m[34m0.28.403.591[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 3116.586 ms
[34m0.28.407.480[0m [33mD [MTP-DIAG] set_logits[idx=3]: 0.826 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.28.407.482[0m [33mD [MTP-DIAG] common_sampler_sample[idx=3]: synchronize=0.004 ms, set_logits=0.908 ms
[0m[34m0.28.408.138[0m [33mD res          send: sending result for task id = 0
[0m[34m0.28.408.183[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.28.408.421[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 1, n_remaining = 63, next token:  8160 'Here'
[0m[34m0.28.408.422[0m [33mD srv  update_slots: run slots completed
[0m[34m0.28.408.422[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.28.408.422[0m [33mD que    start_loop: processing new tasks
[0m[34m0.28.408.425[0m [33mD que    start_loop: processing task, id = 2
[0m[34m0.28.408.426[0m [33mD que    start_loop: update slots
[0m[34m0.28.408.426[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.28.408.427[0m [33mD que          post: new task, id = 3, front = 0
[0m[34m0.28.408.474[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 62
[0m[34m0.28.408.654[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.28.408.773[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.027 ms
[34m0.28.408.795[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.021 ms
[34m0.28.408.805[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.009 ms, reused=0
[34m0.28.409.466[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.28.415.502[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 6.695 ms
[34m0.28.425.499[0m [32mI [0m[MTP-DIAG] decode D2H: total=9.993 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=9.993 ms
[34m0.28.429.527[0m [33mD [MTP-DIAG] set_logits[idx=0]: 3.337 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.28.429.529[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.306 ms, set_logits=3.342 ms
[0m[34m0.28.429.764[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    579 (   1.000) ''s'
[0m[34m0.28.429.766[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    725 (   0.000) '’s'
[0m[34m0.28.429.863[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   7047 (   0.000) ' thinking'
[0m[34m0.28.429.927[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 1)
[34m0.28.429.991[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m0.28.430.404[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.28.430.557[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.565 ms
[34m0.28.432.961[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.401 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.401 ms
[34m0.28.433.194[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.133 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.28.433.196[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.136 ms
[0m[34m0.28.433.342[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    264 (   1.000) ' a'
[0m[34m0.28.433.343[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   7047 (   0.000) ' thinking'
[0m[34m0.28.433.345[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    821 (   0.000) ' my'
[0m[34m0.28.433.346[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 18, call_count = 1, gen = 2
[0m[34m0.28.433.348[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 24.870 ms
[34m0.28.433.474[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=8160, #tokens=18, #draft=2, pos_next=18
[0m[34m0.28.433.477[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m0.28.433.477[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.28.433.478[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.28.433.533[0m [33mD set_embeddings: value = 0
[0m[34m0.28.433.549[0m [33mD output_reserve: reallocating output buffer from size 40.95 MiB to 42.84 MiB
[0m[34m0.28.445.293[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=3, n_outputs=3)
[34m0.28.445.901[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 0.564 ms
[34m0.28.446.408[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 0.505 ms
[34m0.28.446.415[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.005 ms, reused=1
[34m0.28.447.054[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.28.455.497[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 9.080 ms
[34m0.29.322.230[0m [32mI [0m[MTP-DIAG] decode D2H: total=866.726 ms, logits=866.702 ms (3 outputs x 248320 vocab), pre_norm=0.023 ms
[34m0.29.322.241[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 888.705 ms (n_tokens=3)
[34m0.29.322.275[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.033 ms
[34m0.29.322.281[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.004 ms (40.000 KiB)
[0m[34m0.29.322.315[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m0.29.322.377[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.025 ms
[34m0.29.322.398[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.29.322.410[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m0.30.709.392[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.30.709.652[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1387.238 ms
[34m0.30.709.655[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.30.709.661[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1387.377 ms (n_tokens=3)
[0m[34m0.32.458.461[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 1748.797 ms
[0m[34m0.32.458.466[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.002 ms
[0m[34m0.32.458.469[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m0.32.458.473[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 3136.196 ms
[34m0.32.462.586[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.174 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.32.462.589[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.182 ms
[0m[34m0.32.462.872[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.137 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.32.462.873[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.139 ms
[0m[34m0.32.463.143[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.137 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.32.463.144[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.139 ms
[0m[34m0.32.463.347[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.892 ms (n_draft=2)
[34m0.32.463.357[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=7047, ids.size=3, n_draft=2
[0m[34m0.32.463.684[0m [33mD res          send: sending result for task id = 0
[0m[34m0.32.463.685[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.32.463.686[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 2, n_remaining = 62, next token:   579 ''s'
[0m[34m0.32.463.688[0m [33mD res          send: sending result for task id = 0
[0m[34m0.32.463.688[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.32.463.688[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 3, n_remaining = 61, next token:   264 ' a'
[0m[34m0.32.463.690[0m [33mD res          send: sending result for task id = 0
[0m[34m0.32.463.690[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.32.463.691[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 4, n_remaining = 60, next token:  7047 ' thinking'
[0m[34m0.32.463.691[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 21
[0m[34m0.32.463.691[0m [33mD srv  update_slots: run slots completed
[0m[34m0.32.463.692[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.32.463.692[0m [33mD que    start_loop: processing new tasks
[0m[34m0.32.463.695[0m [33mD que    start_loop: processing task, id = 3
[0m[34m0.32.463.695[0m [33mD que    start_loop: update slots
[0m[34m0.32.463.696[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.32.463.697[0m [33mD que          post: new task, id = 4, front = 0
[0m[34m0.32.463.699[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 59
[0m[34m0.32.463.728[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.32.463.785[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m0.32.463.805[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.32.463.812[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m0.32.464.341[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.32.464.537[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.724 ms
[34m0.32.469.670[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.131 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.130 ms
[34m0.32.469.964[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.182 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.32.469.965[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.186 ms
[0m[34m0.32.470.190[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   1817 (   1.000) ' process'
[0m[34m0.32.470.191[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   7047 (   0.000) ' thinking'
[0m[34m0.32.470.194[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   8340 (   0.000) ' Process'
[0m[34m0.32.470.211[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 2)
[34m0.32.470.215[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m0.32.470.480[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.32.470.645[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.429 ms
[34m0.32.473.405[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.758 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.758 ms
[34m0.32.473.623[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.130 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.32.473.624[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.133 ms
[0m[34m0.32.473.768[0m [33mD  - seq_id 0, draft candidate   0, pos   1:     25 (   0.995) ':'
[0m[34m0.32.473.771[0m [33mD  - seq_id 0, draft candidate   1, pos   1:    421 (   0.005) ' that'
[0m[34m0.32.473.775[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    271 (   0.000) '

'
[0m[34m0.32.473.776[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 21, call_count = 2, gen = 2
[0m[34m0.32.473.778[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 10.076 ms
[34m0.32.473.901[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=7047, #tokens=21, #draft=2, pos_next=21
[0m[34m0.32.473.902[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m0.32.473.903[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.32.473.904[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.32.473.905[0m [33mD set_embeddings: value = 0
[0m[34m0.32.473.922[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 2)
[34m0.32.473.925[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.32.492.921[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.32.501.224[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 27.298 ms
[34m0.33.282.122[0m [32mI [0m[MTP-DIAG] decode D2H: total=780.889 ms, logits=780.856 ms (3 outputs x 248320 vocab), pre_norm=0.032 ms
[34m0.33.282.159[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 808.248 ms (n_tokens=3)
[34m0.33.282.169[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.010 ms
[34m0.33.282.175[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m0.33.282.208[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m0.33.282.272[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.025 ms
[34m0.33.282.292[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.021 ms
[34m0.33.282.300[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m0.34.670.345[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.34.670.606[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1388.302 ms
[34m0.34.670.611[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.34.670.614[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1388.436 ms (n_tokens=3)
[0m[34m0.35.299.308[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 628.692 ms
[0m[34m0.35.299.313[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.001 ms
[0m[34m0.35.299.316[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m0.35.299.321[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2017.150 ms
[34m0.35.299.777[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.159 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.35.299.778[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.168 ms
[0m[34m0.35.300.023[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.122 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.35.300.024[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.124 ms
[0m[34m0.35.300.248[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.35.300.249[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m0.35.300.365[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.758 ms (n_draft=2)
[34m0.35.300.373[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=271, ids.size=3, n_draft=2
[0m[34m0.35.300.594[0m [33mD res          send: sending result for task id = 0
[0m[34m0.35.300.596[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.35.300.598[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 5, n_remaining = 59, next token:  1817 ' process'
[0m[34m0.35.300.599[0m [33mD res          send: sending result for task id = 0
[0m[34m0.35.300.599[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.35.300.599[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 6, n_remaining = 58, next token:    25 ':'
[0m[34m0.35.302.724[0m [33mD res          send: sending result for task id = 0
[0m[34m0.35.302.853[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.35.302.855[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 7, n_remaining = 57, next token:   271 '

'
[0m[34m0.35.302.856[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 24
[0m[34m0.35.302.856[0m [33mD srv  update_slots: run slots completed
[0m[34m0.35.302.857[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.35.302.857[0m [33mD que    start_loop: processing new tasks
[0m[34m0.35.302.860[0m [33mD que    start_loop: processing task, id = 4
[0m[34m0.35.302.861[0m [33mD que    start_loop: update slots
[0m[34m0.35.302.861[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.35.302.863[0m [33mD que          post: new task, id = 5, front = 0
[0m[34m0.35.302.864[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 56
[0m[34m0.35.302.895[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.35.302.954[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m0.35.302.976[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.021 ms
[34m0.35.302.982[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.006 ms, reused=1
[34m0.35.303.270[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.35.303.455[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.473 ms
[34m0.35.308.144[0m [32mI [0m[MTP-DIAG] decode D2H: total=4.687 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=4.687 ms
[34m0.35.308.439[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.178 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.35.308.440[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.182 ms
[0m[34m0.35.308.537[0m [33mD  - seq_id 0, draft candidate   0, pos   0:     16 (   0.999) '1'
[0m[34m0.35.308.538[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    760 (   0.001) 'The'
[0m[34m0.35.308.841[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   3833 (   0.000) 'One'
[0m[34m0.35.308.862[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 3)
[34m0.35.308.866[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m0.35.308.957[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.35.309.121[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.253 ms
[34m0.35.311.518[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.395 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.395 ms
[34m0.35.311.758[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.152 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.35.311.760[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.156 ms
[0m[34m0.35.311.862[0m [33mD  - seq_id 0, draft candidate   0, pos   1:     13 (   1.000) '.'
[0m[34m0.35.311.865[0m [33mD  - seq_id 0, draft candidate   1, pos   1:     17 (   0.000) '2'
[0m[34m0.35.311.988[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    220 (   0.000) ' '
[0m[34m0.35.311.992[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 24, call_count = 3, gen = 2
[0m[34m0.35.311.993[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.126 ms
[34m0.35.312.123[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=271, #tokens=24, #draft=2, pos_next=24
[0m[34m0.35.312.125[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m0.35.312.126[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.35.312.127[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.35.312.128[0m [33mD set_embeddings: value = 0
[0m[34m0.35.312.148[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 3)
[34m0.35.312.154[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.36.447.553[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.36.455.516[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1143.358 ms
[34m0.37.219.095[0m [32mI [0m[MTP-DIAG] decode D2H: total=763.571 ms, logits=763.549 ms (3 outputs x 248320 vocab), pre_norm=0.021 ms
[34m0.37.219.102[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1906.973 ms (n_tokens=3)
[34m0.37.219.142[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.034 ms
[34m0.37.219.149[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m0.37.219.183[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m0.37.219.245[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.025 ms
[34m0.37.219.266[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.37.219.274[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.008 ms, reused=1
[34m0.38.608.497[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.38.608.785[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1389.505 ms
[34m0.38.608.790[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.001 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.38.608.794[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1389.643 ms (n_tokens=3)
[0m[34m0.39.235.539[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.743 ms
[0m[34m0.39.235.545[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.002 ms
[0m[34m0.39.235.548[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m0.39.235.554[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2016.410 ms
[34m0.39.236.003[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.154 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.39.236.011[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.002 ms, set_logits=0.159 ms
[0m[34m0.39.236.267[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.133 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.39.236.268[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.135 ms
[0m[34m0.39.236.493[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.107 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.39.236.494[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.109 ms
[0m[34m0.39.236.606[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.764 ms (n_draft=2)
[34m0.39.236.614[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=220, ids.size=3, n_draft=2
[0m[34m0.39.239.723[0m [33mD res          send: sending result for task id = 0
[0m[34m0.39.239.732[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.39.239.742[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 8, n_remaining = 56, next token:    16 '1'
[0m[34m0.39.239.751[0m [33mD res          send: sending result for task id = 0
[0m[34m0.39.239.751[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.39.239.752[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 9, n_remaining = 55, next token:    13 '.'
[0m[34m0.39.239.753[0m [33mD res          send: sending result for task id = 0
[0m[34m0.39.239.753[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.39.239.755[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 10, n_remaining = 54, next token:   220 ' '
[0m[34m0.39.239.755[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 27
[0m[34m0.39.239.755[0m [33mD srv  update_slots: run slots completed
[0m[34m0.39.239.756[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.39.239.757[0m [33mD que    start_loop: processing new tasks
[0m[34m0.39.239.760[0m [33mD que    start_loop: processing task, id = 5
[0m[34m0.39.239.761[0m [33mD que    start_loop: update slots
[0m[34m0.39.239.761[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.39.239.762[0m [33mD que          post: new task, id = 6, front = 0
[0m[34m0.39.239.764[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 53
[0m[34m0.39.239.796[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.39.239.855[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.023 ms
[34m0.39.239.876[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.39.239.881[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m0.39.240.231[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.39.240.418[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.535 ms
[34m0.39.245.622[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.201 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.201 ms
[34m0.39.245.933[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.200 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.39.245.934[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.203 ms
[0m[34m0.39.246.311[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   2972 (   0.998) ' **'
[0m[34m0.39.246.540[0m [33mD  - seq_id 0, draft candidate   1, pos   0:  22903 (   0.001) ' analyze'
[0m[34m0.39.246.670[0m [33mD  - seq_id 0, draft candidate   2, pos   0:  36189 (   0.000) ' Analy'
[0m[34m0.39.246.691[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 4)
[34m0.39.246.695[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m0.39.246.995[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.39.247.162[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.465 ms
[34m0.39.249.552[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.389 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.388 ms
[34m0.39.249.791[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.148 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.39.249.793[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.152 ms
[0m[34m0.39.249.963[0m [33mD  - seq_id 0, draft candidate   0, pos   1:   2014 (   1.000) 'An'
[0m[34m0.39.250.111[0m [33mD  - seq_id 0, draft candidate   1, pos   1:  59898 (   0.000) 'Anal'
[0m[34m0.39.250.173[0m [33mD  - seq_id 0, draft candidate   2, pos   1:   1421 (   0.000) 'User'
[0m[34m0.39.250.175[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 27, call_count = 4, gen = 2
[0m[34m0.39.250.177[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 10.410 ms
[34m0.39.250.307[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=220, #tokens=27, #draft=2, pos_next=27
[0m[34m0.39.250.309[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m0.39.250.311[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.39.250.311[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.39.250.312[0m [33mD set_embeddings: value = 0
[0m[34m0.39.250.331[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 4)
[34m0.39.250.335[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.40.388.058[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.40.396.188[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1145.851 ms
[34m0.41.159.105[0m [32mI [0m[MTP-DIAG] decode D2H: total=762.908 ms, logits=762.883 ms (3 outputs x 248320 vocab), pre_norm=0.024 ms
[34m0.41.159.112[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1908.798 ms (n_tokens=3)
[34m0.41.162.028[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.009 ms
[34m0.41.162.066[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.019 ms (40.000 KiB)
[0m[34m0.41.162.099[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m0.41.162.182[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.049 ms
[34m0.41.162.203[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.41.162.211[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m0.42.551.005[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.42.551.281[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1389.066 ms
[34m0.42.551.285[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.42.551.288[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1389.219 ms (n_tokens=3)
[0m[34m0.43.177.456[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.166 ms
[0m[34m0.43.177.461[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.001 ms
[0m[34m0.43.177.464[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m0.43.177.469[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2015.429 ms
[34m0.43.177.919[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.154 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.43.180.821[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.159 ms
[0m[34m0.43.181.110[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.137 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.43.181.111[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.140 ms
[0m[34m0.43.181.401[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.139 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.43.181.402[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.000 ms, set_logits=0.141 ms
[0m[34m0.43.181.551[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 3.793 ms (n_draft=2)
[34m0.43.181.561[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=53983, ids.size=3, n_draft=2
[0m[34m0.43.181.810[0m [33mD res          send: sending result for task id = 0
[0m[34m0.43.181.811[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.43.181.813[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 11, n_remaining = 53, next token:  2972 ' **'
[0m[34m0.43.181.906[0m [33mD res          send: sending result for task id = 0
[0m[34m0.43.181.907[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.43.181.908[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 12, n_remaining = 52, next token:  2014 'An'
[0m[34m0.43.182.006[0m [33mD res          send: sending result for task id = 0
[0m[34m0.43.182.007[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.43.182.008[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 13, n_remaining = 51, next token: 53983 'alyze'
[0m[34m0.43.182.009[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 30
[0m[34m0.43.182.010[0m [33mD srv  update_slots: run slots completed
[0m[34m0.43.182.010[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.43.182.011[0m [33mD que    start_loop: processing new tasks
[0m[34m0.43.182.013[0m [33mD que    start_loop: processing task, id = 6
[0m[34m0.43.182.014[0m [33mD que    start_loop: update slots
[0m[34m0.43.182.014[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.43.182.015[0m [33mD que          post: new task, id = 7, front = 0
[0m[34m0.43.182.017[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 50
[0m[34m0.43.182.133[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.43.182.193[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.023 ms
[34m0.43.182.213[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.43.182.219[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m0.43.182.683[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.43.182.871[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.652 ms
[34m0.43.188.037[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.164 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.164 ms
[34m0.43.188.352[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.201 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.43.188.353[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.205 ms
[0m[34m0.43.188.561[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   2570 (   0.997) ' User'
[0m[34m0.43.188.562[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    279 (   0.002) ' the'
[0m[34m0.43.188.598[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   1156 (   0.001) ' user'
[0m[34m0.43.188.614[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 5)
[34m0.43.188.618[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.002 ms, reused=1
[34m0.43.188.854[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.43.188.997[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.378 ms
[34m0.43.191.397[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.399 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.399 ms
[34m0.43.191.640[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.148 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.43.191.641[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.157 ms
[0m[34m0.43.191.847[0m [33mD  - seq_id 0, draft candidate   0, pos   1:   5396 (   0.869) ' Input'
[0m[34m0.43.191.883[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   5952 (   0.103) ' Request'
[0m[34m0.43.191.967[0m [33mD  - seq_id 0, draft candidate   2, pos   1:  11033 (   0.020) ' Query'
[0m[34m0.43.191.969[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 30, call_count = 5, gen = 2
[0m[34m0.43.191.970[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.951 ms
[34m0.43.192.103[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=53983, #tokens=30, #draft=2, pos_next=30
[0m[34m0.43.192.105[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m0.43.192.196[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.43.192.197[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.43.192.200[0m [33mD set_embeddings: value = 0
[0m[34m0.43.192.218[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 5)
[34m0.43.192.221[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.44.326.411[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.44.334.371[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1142.147 ms
[34m0.45.105.009[0m [32mI [0m[MTP-DIAG] decode D2H: total=770.630 ms, logits=770.591 ms (3 outputs x 248320 vocab), pre_norm=0.038 ms
[34m0.45.105.017[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1912.815 ms (n_tokens=3)
[34m0.45.105.052[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.035 ms
[34m0.45.105.058[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m0.45.105.093[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m0.45.105.158[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.029 ms
[34m0.45.105.181[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.45.105.188[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m0.46.497.399[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.46.497.671[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1392.479 ms
[34m0.46.497.674[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.46.497.677[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1392.616 ms (n_tokens=3)
[0m[34m0.47.123.278[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 625.599 ms
[0m[34m0.47.123.284[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.002 ms
[0m[34m0.47.123.287[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m0.47.123.293[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2018.240 ms
[34m0.47.123.741[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.162 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.47.123.748[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.166 ms
[0m[34m0.47.123.993[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.122 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.47.123.995[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.000 ms, set_logits=0.125 ms
[0m[34m0.47.124.197[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.47.124.199[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m0.47.124.293[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.720 ms (n_draft=2)
[34m0.47.124.304[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=64700, ids.size=3, n_draft=2
[0m[34m0.47.124.523[0m [33mD res          send: sending result for task id = 0
[0m[34m0.47.124.524[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.47.124.526[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 14, n_remaining = 50, next token:  2570 ' User'
[0m[34m0.47.124.528[0m [33mD res          send: sending result for task id = 0
[0m[34m0.47.124.528[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.47.124.528[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 15, n_remaining = 49, next token:  5396 ' Input'
[0m[34m0.47.127.606[0m [33mD res          send: sending result for task id = 0
[0m[34m0.47.127.608[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.47.127.609[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 16, n_remaining = 48, next token: 64700 ':**'
[0m[34m0.47.127.610[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 33
[0m[34m0.47.127.611[0m [33mD srv  update_slots: run slots completed
[0m[34m0.47.127.612[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.47.127.612[0m [33mD que    start_loop: processing new tasks
[0m[34m0.47.127.615[0m [33mD que    start_loop: processing task, id = 7
[0m[34m0.47.127.616[0m [33mD que    start_loop: update slots
[0m[34m0.47.127.740[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.47.127.744[0m [33mD que          post: new task, id = 8, front = 0
[0m[34m0.47.127.748[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 47
[0m[34m0.47.127.779[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.47.127.841[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m0.47.127.862[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.021 ms
[34m0.47.127.868[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m0.47.128.402[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.47.128.721[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.725 ms
[34m0.47.133.771[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.045 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.044 ms
[34m0.47.134.069[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.181 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.47.134.070[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.006 ms, set_logits=0.185 ms
[0m[34m0.47.134.166[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    198 (   1.000) '
'
[0m[34m0.47.134.170[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    561 (   0.000) ' The'
[0m[34m0.47.134.170[0m [33mD  - seq_id 0, draft candidate   2, pos   0:    695 (   0.000) ' 
'
[0m[34m0.47.134.238[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 6)
[34m0.47.134.242[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m0.47.134.319[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.47.134.476[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.233 ms
[34m0.47.137.336[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.857 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.857 ms
[34m0.47.137.555[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.131 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.47.137.557[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.002 ms, set_logits=0.134 ms
[0m[34m0.47.137.650[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    256 (   1.000) '  '
[0m[34m0.47.137.651[0m [33mD  - seq_id 0, draft candidate   1, pos   1:    257 (   0.000) '    '
[0m[34m0.47.137.652[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    262 (   0.000) '   '
[0m[34m0.47.137.653[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 33, call_count = 6, gen = 2
[0m[34m0.47.137.654[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.904 ms
[34m0.47.137.775[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=64700, #tokens=33, #draft=2, pos_next=33
[0m[34m0.47.137.777[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m0.47.137.778[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.47.137.780[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.47.137.781[0m [33mD set_embeddings: value = 0
[0m[34m0.47.137.798[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 6)
[34m0.47.137.801[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.48.272.777[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.48.280.482[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1142.678 ms
[34m0.49.044.015[0m [32mI [0m[MTP-DIAG] decode D2H: total=763.526 ms, logits=763.503 ms (3 outputs x 248320 vocab), pre_norm=0.022 ms
[34m0.49.044.023[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1906.240 ms (n_tokens=3)
[34m0.49.044.056[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.034 ms
[34m0.49.044.062[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m0.49.044.097[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m0.49.044.162[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.029 ms
[34m0.49.044.182[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.49.044.190[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m0.50.428.466[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.50.428.759[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1384.552 ms
[34m0.50.428.763[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.50.428.766[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1384.701 ms (n_tokens=3)
[0m[34m0.51.054.647[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 625.878 ms
[0m[34m0.51.054.653[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.001 ms
[0m[34m0.51.054.655[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m0.51.054.661[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2010.603 ms
[34m0.51.055.110[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.157 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.51.055.112[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.162 ms
[0m[34m0.51.055.369[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.120 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.51.055.370[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.122 ms
[0m[34m0.51.055.565[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.51.055.566[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.000 ms, set_logits=0.107 ms
[0m[34m0.51.055.673[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.728 ms (n_draft=2)
[34m0.51.055.682[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=471, ids.size=3, n_draft=2
[0m[34m0.51.055.903[0m [33mD res          send: sending result for task id = 0
[0m[34m0.51.055.904[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.51.055.906[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 17, n_remaining = 47, next token:   198 '
'
[0m[34m0.51.055.907[0m [33mD res          send: sending result for task id = 0
[0m[34m0.51.055.908[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.51.055.908[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 18, n_remaining = 46, next token:   256 '  '
[0m[34m0.51.055.915[0m [33mD res          send: sending result for task id = 0
[0m[34m0.51.055.916[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.51.055.916[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 19, n_remaining = 45, next token:   471 ' -'
[0m[34m0.51.055.917[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 36
[0m[34m0.51.055.917[0m [33mD srv  update_slots: run slots completed
[0m[34m0.51.055.918[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.51.055.918[0m [33mD que    start_loop: processing new tasks
[0m[34m0.51.055.921[0m [33mD que    start_loop: processing task, id = 8
[0m[34m0.51.055.922[0m [33mD que    start_loop: update slots
[0m[34m0.51.055.922[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.51.055.923[0m [33mD que          post: new task, id = 9, front = 0
[0m[34m0.51.055.925[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 44
[0m[34m0.51.055.959[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.51.056.021[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.026 ms
[34m0.51.056.042[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.51.056.048[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m0.51.059.358[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.51.059.549[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 3.499 ms
[34m0.51.065.149[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.599 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.598 ms
[34m0.51.065.435[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.174 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.51.065.437[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.178 ms
[0m[34m0.51.065.534[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   2972 (   1.000) ' **'
[0m[34m0.51.065.535[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   5952 (   0.000) ' Request'
[0m[34m0.51.065.536[0m [33mD  - seq_id 0, draft candidate   2, pos   0:    328 (   0.000) ' "'
[0m[34m0.51.065.555[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 7)
[34m0.51.065.560[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m0.51.065.637[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.51.065.793[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.232 ms
[34m0.51.068.193[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.399 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.399 ms
[34m0.51.068.413[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.131 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.51.068.414[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.134 ms
[0m[34m0.51.068.711[0m [33mD  - seq_id 0, draft candidate   0, pos   1:  25562 (   0.553) 'Topic'
[0m[34m0.51.068.808[0m [33mD  - seq_id 0, draft candidate   1, pos   1:  14162 (   0.207) 'Question'
[0m[34m0.51.068.809[0m [33mD  - seq_id 0, draft candidate   2, pos   1:   1835 (   0.110) 'Request'
[0m[34m0.51.068.811[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 36, call_count = 7, gen = 2
[0m[34m0.51.068.813[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 12.885 ms
[34m0.51.068.935[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=471, #tokens=36, #draft=2, pos_next=36
[0m[34m0.51.068.937[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m0.51.068.938[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.51.068.939[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.51.068.939[0m [33mD set_embeddings: value = 0
[0m[34m0.51.068.959[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 7)
[34m0.51.068.963[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.52.202.874[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.52.210.807[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1141.841 ms
[34m0.52.974.367[0m [32mI [0m[MTP-DIAG] decode D2H: total=763.551 ms, logits=763.517 ms (3 outputs x 248320 vocab), pre_norm=0.032 ms
[34m0.52.974.375[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1905.434 ms (n_tokens=3)
[34m0.52.974.411[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.035 ms
[34m0.52.974.417[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m0.52.974.455[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m0.52.974.515[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m0.52.974.538[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.022 ms
[34m0.52.974.560[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.021 ms, reused=1
[34m0.54.363.336[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.54.363.626[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1389.062 ms
[34m0.54.363.631[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.54.363.639[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1389.218 ms (n_tokens=3)
[0m[34m0.54.990.547[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.905 ms
[0m[34m0.54.990.553[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.001 ms
[0m[34m0.54.990.556[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m0.54.990.561[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2016.148 ms
[34m0.54.991.013[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.160 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.54.991.015[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.165 ms
[0m[34m0.54.991.259[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.121 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.54.991.260[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.122 ms
[0m[34m0.54.991.482[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.54.991.484[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.108 ms
[0m[34m0.54.991.598[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.752 ms (n_draft=2)
[34m0.54.991.606[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=64700, ids.size=3, n_draft=2
[0m[34m0.54.991.833[0m [33mD res          send: sending result for task id = 0
[0m[34m0.54.991.834[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.54.991.836[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 20, n_remaining = 44, next token:  2972 ' **'
[0m[34m0.54.991.837[0m [33mD res          send: sending result for task id = 0
[0m[34m0.54.991.837[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.54.991.837[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 21, n_remaining = 43, next token: 25562 'Topic'
[0m[34m0.54.991.838[0m [33mD res          send: sending result for task id = 0
[0m[34m0.54.991.838[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.54.991.839[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 22, n_remaining = 42, next token: 64700 ':**'
[0m[34m0.54.991.839[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 39
[0m[34m0.54.991.839[0m [33mD srv  update_slots: run slots completed
[0m[34m0.54.991.840[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.54.991.840[0m [33mD que    start_loop: processing new tasks
[0m[34m0.54.991.843[0m [33mD que    start_loop: processing task, id = 9
[0m[34m0.54.991.844[0m [33mD que    start_loop: update slots
[0m[34m0.54.991.844[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.54.991.845[0m [33mD que          post: new task, id = 10, front = 0
[0m[34m0.54.991.846[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 41
[0m[34m0.54.991.875[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.54.991.935[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m0.54.991.956[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m0.54.991.963[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.006 ms, reused=1
[34m0.54.992.306[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.54.992.485[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.522 ms
[34m0.54.997.152[0m [32mI [0m[MTP-DIAG] decode D2H: total=4.664 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=4.664 ms
[34m0.54.997.451[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.187 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.54.997.453[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.190 ms
[0m[34m0.55.000.526[0m [33mD  - seq_id 0, draft candidate   0, pos   0:  53456 (   1.000) ' Quantum'
[0m[34m0.55.000.619[0m [33mD  - seq_id 0, draft candidate   1, pos   0:  30407 (   0.000) ' Quant'
[0m[34m0.55.000.704[0m [33mD  - seq_id 0, draft candidate   2, pos   0:  29144 (   0.000) ' quantum'
[0m[34m0.55.000.724[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 8)
[34m0.55.000.729[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m0.55.000.978[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.55.001.144[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.415 ms
[34m0.55.003.532[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.387 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.387 ms
[34m0.55.003.758[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.136 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.55.003.759[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.140 ms
[0m[34m0.55.003.939[0m [33mD  - seq_id 0, draft candidate   0, pos   1:  23470 (   0.965) ' computing'
[0m[34m0.55.004.021[0m [33mD  - seq_id 0, draft candidate   1, pos   1:  44255 (   0.035) ' Computing'
[0m[34m0.55.004.113[0m [33mD  - seq_id 0, draft candidate   2, pos   1:  17943 (   0.000) ' computers'
[0m[34m0.55.004.115[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 39, call_count = 8, gen = 2
[0m[34m0.55.004.117[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 12.267 ms
[34m0.55.004.239[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=64700, #tokens=39, #draft=2, pos_next=39
[0m[34m0.55.004.241[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m0.55.004.242[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.55.004.242[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.55.004.243[0m [33mD set_embeddings: value = 0
[0m[34m0.55.004.260[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 8)
[34m0.55.004.263[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.56.137.657[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.56.145.250[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1140.985 ms
[34m0.56.909.885[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.626 ms, logits=764.592 ms (3 outputs x 248320 vocab), pre_norm=0.033 ms
[34m0.56.909.917[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1905.674 ms (n_tokens=3)
[34m0.56.909.927[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.010 ms
[34m0.56.909.934[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.004 ms (40.000 KiB)
[0m[34m0.56.909.969[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m0.56.910.029[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.023 ms
[34m0.56.910.054[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.024 ms
[34m0.56.910.062[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m0.58.296.183[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.58.296.430[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1386.365 ms
[34m0.58.296.434[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.58.296.436[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1386.500 ms (n_tokens=3)
[0m[34m0.58.922.401[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 625.962 ms
[0m[34m0.58.922.406[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.002 ms
[0m[34m0.58.922.408[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m0.58.922.414[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2012.485 ms
[34m0.58.922.862[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.157 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.58.922.863[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.161 ms
[0m[34m0.58.923.117[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.128 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.58.923.118[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.130 ms
[0m[34m0.58.923.315[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.58.923.316[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m0.58.923.409[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.711 ms (n_draft=2)
[34m0.58.923.417[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=198, ids.size=3, n_draft=2
[0m[34m0.58.923.642[0m [33mD res          send: sending result for task id = 0
[0m[34m0.58.923.644[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.58.923.646[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 23, n_remaining = 41, next token: 53456 ' Quantum'
[0m[34m0.58.923.647[0m [33mD res          send: sending result for task id = 0
[0m[34m0.58.923.647[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.58.923.648[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 24, n_remaining = 40, next token: 23470 ' computing'
[0m[34m0.58.923.649[0m [33mD res          send: sending result for task id = 0
[0m[34m0.58.923.649[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.58.923.650[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 25, n_remaining = 39, next token:   198 '
'
[0m[34m0.58.923.650[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 42
[0m[34m0.58.923.651[0m [33mD srv  update_slots: run slots completed
[0m[34m0.58.923.651[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.58.923.652[0m [33mD que    start_loop: processing new tasks
[0m[34m0.58.923.654[0m [33mD que    start_loop: processing task, id = 10
[0m[34m0.58.923.655[0m [33mD que    start_loop: update slots
[0m[34m0.58.923.655[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.58.923.656[0m [33mD que          post: new task, id = 11, front = 0
[0m[34m0.58.923.657[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 38
[0m[34m0.58.923.686[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.58.923.748[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.025 ms
[34m0.58.923.769[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m0.58.923.775[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m0.58.924.019[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.58.924.194[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.418 ms
[34m0.58.928.853[0m [32mI [0m[MTP-DIAG] decode D2H: total=4.657 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=4.656 ms
[34m0.58.929.150[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.184 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.58.929.151[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.188 ms
[0m[34m0.58.929.271[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    256 (   0.994) '  '
[0m[34m0.58.929.273[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    220 (   0.005) ' '
[0m[34m0.58.929.273[0m [33mD  - seq_id 0, draft candidate   2, pos   0:    471 (   0.001) ' -'
[0m[34m0.58.929.289[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 9)
[34m0.58.929.293[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m0.58.929.375[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.58.929.519[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.226 ms
[34m0.58.931.932[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.411 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.411 ms
[34m0.58.932.150[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.130 ms, path=sampled_logits, n_vocab=248320
[0m[34m0.58.932.151[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.133 ms
[0m[34m0.58.932.243[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    471 (   1.000) ' -'
[0m[34m0.58.932.244[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   2972 (   0.000) ' **'
[0m[34m0.58.932.415[0m [33mD  - seq_id 0, draft candidate   2, pos   1:  12091 (   0.000) ' ---'
[0m[34m0.58.932.419[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 42, call_count = 9, gen = 2
[0m[34m0.58.932.420[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 8.760 ms
[34m0.58.932.556[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=198, #tokens=42, #draft=2, pos_next=42
[0m[34m0.58.932.557[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m0.58.932.559[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.58.932.559[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.58.932.560[0m [33mD set_embeddings: value = 0
[0m[34m0.58.932.580[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 9)
[34m0.58.932.584[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m1.00.063.408[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.00.071.125[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1138.537 ms
[34m1.00.837.808[0m [32mI [0m[MTP-DIAG] decode D2H: total=766.675 ms, logits=766.643 ms (3 outputs x 248320 vocab), pre_norm=0.030 ms
[34m1.00.837.816[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1905.255 ms (n_tokens=3)
[34m1.00.837.852[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.036 ms
[34m1.00.837.859[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.004 ms (40.000 KiB)
[0m[34m1.00.837.893[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.00.837.958[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.028 ms
[34m1.00.837.992[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.034 ms
[34m1.00.838.001[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m1.02.225.941[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.02.226.406[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1388.399 ms
[34m1.02.226.410[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.02.226.413[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1388.551 ms (n_tokens=3)
[0m[34m1.02.852.064[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 625.648 ms
[0m[34m1.02.852.070[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.002 ms
[0m[34m1.02.852.073[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m1.02.852.078[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2014.224 ms
[34m1.02.852.528[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.156 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.02.852.530[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.162 ms
[0m[34m1.02.852.788[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.130 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.02.852.789[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.131 ms
[0m[34m1.02.853.018[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.108 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.02.853.019[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.111 ms
[0m[34m1.02.853.116[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.752 ms (n_draft=2)
[34m1.02.853.124[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=2972, ids.size=3, n_draft=2
[0m[34m1.02.853.349[0m [33mD res          send: sending result for task id = 0
[0m[34m1.02.853.350[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.02.853.352[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 26, n_remaining = 38, next token:   256 '  '
[0m[34m1.02.853.353[0m [33mD res          send: sending result for task id = 0
[0m[34m1.02.853.353[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.02.853.354[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 27, n_remaining = 37, next token:   471 ' -'
[0m[34m1.02.853.355[0m [33mD res          send: sending result for task id = 0
[0m[34m1.02.853.355[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.02.853.355[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 28, n_remaining = 36, next token:  2972 ' **'
[0m[34m1.02.853.356[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 45
[0m[34m1.02.853.357[0m [33mD srv  update_slots: run slots completed
[0m[34m1.02.853.358[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.02.853.358[0m [33mD que    start_loop: processing new tasks
[0m[34m1.02.853.361[0m [33mD que    start_loop: processing task, id = 11
[0m[34m1.02.853.362[0m [33mD que    start_loop: update slots
[0m[34m1.02.853.362[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.02.853.363[0m [33mD que          post: new task, id = 12, front = 0
[0m[34m1.02.853.364[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 35
[0m[34m1.02.853.396[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.02.853.456[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m1.02.853.477[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m1.02.853.483[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.02.853.795[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.02.853.982[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.498 ms
[34m1.02.859.027[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.042 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.042 ms
[34m1.02.859.326[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.188 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.02.859.328[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.191 ms
[0m[34m1.02.862.368[0m [33mD  - seq_id 0, draft candidate   0, pos   0:  17355 (   0.993) 'Constraint'
[0m[34m1.02.862.510[0m [33mD  - seq_id 0, draft candidate   1, pos   0:  73211 (   0.005) 'Requirement'
[0m[34m1.02.862.513[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   3925 (   0.001) 'Format'
[0m[34m1.02.862.536[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 10)
[34m1.02.862.541[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m1.02.862.836[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.02.863.005[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.463 ms
[34m1.02.865.397[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.389 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.389 ms
[34m1.02.865.636[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.149 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.02.865.638[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.155 ms
[0m[34m1.02.865.738[0m [33mD  - seq_id 0, draft candidate   0, pos   1:  64700 (   0.997) ':**'
[0m[34m1.02.865.739[0m [33mD  - seq_id 0, draft candidate   1, pos   1:    220 (   0.003) ' '
[0m[34m1.02.865.740[0m [33mD  - seq_id 0, draft candidate   2, pos   1:     14 (   0.000) '/'
[0m[34m1.02.865.742[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 45, call_count = 10, gen = 2
[0m[34m1.02.865.743[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 12.375 ms
[34m1.02.865.878[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=2972, #tokens=45, #draft=2, pos_next=45
[0m[34m1.02.865.879[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.02.865.880[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.02.865.880[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.02.865.881[0m [33mD set_embeddings: value = 0
[0m[34m1.02.865.900[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 10)
[34m1.02.865.904[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m1.04.001.182[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.04.009.193[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1143.287 ms
[34m1.04.773.575[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.377 ms, logits=764.355 ms (3 outputs x 248320 vocab), pre_norm=0.022 ms
[34m1.04.773.582[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1907.699 ms (n_tokens=3)
[34m1.04.773.616[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.033 ms
[34m1.04.773.622[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.002 ms (40.000 KiB)
[0m[34m1.04.773.659[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.04.773.728[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.032 ms
[34m1.04.773.748[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m1.04.773.756[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.008 ms, reused=1
[34m1.06.167.040[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.06.167.266[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1393.506 ms
[34m1.06.167.269[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.06.167.272[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1393.648 ms (n_tokens=3)
[0m[34m1.06.792.765[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 625.488 ms
[0m[34m1.06.792.773[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.003 ms
[0m[34m1.06.792.776[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m1.06.792.782[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2019.165 ms
[34m1.06.793.224[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.153 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.06.793.226[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.160 ms
[0m[34m1.06.793.467[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.121 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.06.793.469[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.000 ms, set_logits=0.124 ms
[0m[34m1.06.793.695[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.110 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.06.793.697[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.112 ms
[0m[34m1.06.793.791[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.728 ms (n_draft=2)
[34m1.06.793.799[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=79091, ids.size=3, n_draft=2
[0m[34m1.06.794.017[0m [33mD res          send: sending result for task id = 0
[0m[34m1.06.794.018[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.06.794.020[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 29, n_remaining = 35, next token: 17355 'Constraint'
[0m[34m1.06.794.021[0m [33mD res          send: sending result for task id = 0
[0m[34m1.06.794.021[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.06.794.021[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 30, n_remaining = 34, next token: 64700 ':**'
[0m[34m1.06.796.982[0m [33mD res          send: sending result for task id = 0
[0m[34m1.06.796.984[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.06.796.986[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 31, n_remaining = 33, next token: 79091 ' Explain'
[0m[34m1.06.796.986[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 48
[0m[34m1.06.796.987[0m [33mD srv  update_slots: run slots completed
[0m[34m1.06.796.988[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.06.796.988[0m [33mD que    start_loop: processing new tasks
[0m[34m1.06.796.991[0m [33mD que    start_loop: processing task, id = 12
[0m[34m1.06.796.992[0m [33mD que    start_loop: update slots
[0m[34m1.06.796.993[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.06.796.994[0m [33mD que          post: new task, id = 13, front = 0
[0m[34m1.06.796.996[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 32
[0m[34m1.06.797.026[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.06.797.088[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m1.06.797.109[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m1.06.797.114[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.06.797.411[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.06.797.590[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.475 ms
[34m1.06.802.689[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.097 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.097 ms
[34m1.06.802.994[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.192 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.06.802.996[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.196 ms
[0m[34m1.06.803.098[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    303 (   0.952) ' in'
[0m[34m1.06.803.099[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    424 (   0.044) ' it'
[0m[34m1.06.803.201[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   6681 (   0.002) ' exactly'
[0m[34m1.06.803.218[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 11)
[34m1.06.803.221[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m1.06.803.411[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.06.803.559[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.337 ms
[34m1.06.806.250[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.690 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.689 ms
[34m1.06.806.481[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.144 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.06.806.483[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.147 ms
[0m[34m1.06.806.596[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    799 (   0.840) ' one'
[0m[34m1.06.806.598[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   6681 (   0.153) ' exactly'
[0m[34m1.06.806.598[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    348 (   0.004) ' *'
[0m[34m1.06.806.599[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 48, call_count = 11, gen = 2
[0m[34m1.06.806.600[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.602 ms
[34m1.06.806.734[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=79091, #tokens=48, #draft=2, pos_next=48
[0m[34m1.06.806.736[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.06.806.737[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.06.806.737[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.06.806.738[0m [33mD set_embeddings: value = 0
[0m[34m1.06.806.757[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 11)
[34m1.06.806.759[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m1.07.945.827[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.07.953.921[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1147.158 ms
[34m1.08.717.996[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.067 ms, logits=764.041 ms (3 outputs x 248320 vocab), pre_norm=0.025 ms
[34m1.08.718.004[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1911.264 ms (n_tokens=3)
[34m1.08.718.040[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.035 ms
[34m1.08.718.047[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.004 ms (40.000 KiB)
[0m[34m1.08.718.083[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.08.718.149[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.029 ms
[34m1.08.718.197[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.022 ms
[34m1.08.718.205[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m1.10.107.494[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.10.107.757[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1389.548 ms
[34m1.10.107.761[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.001 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.10.107.765[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1389.716 ms (n_tokens=3)
[0m[34m1.10.734.616[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.849 ms
[0m[34m1.10.734.621[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.001 ms
[0m[34m1.10.734.623[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m1.10.734.629[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2016.587 ms
[34m1.10.735.071[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.154 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.10.735.073[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.160 ms
[0m[34m1.10.735.196[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.286 ms (n_draft=2)
[34m1.10.735.205[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=424, ids.size=1, n_draft=2
[0m[34m1.10.735.426[0m [33mD res          send: sending result for task id = 0
[0m[34m1.10.735.426[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.10.735.428[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 32, n_remaining = 32, next token:   424 ' it'
[0m[34m1.10.735.429[0m [33mD slot update_slots: id  0 | task 0 | accepted 0/2 draft tokens, new n_tokens = 49
[0m[34m1.10.735.429[0m [33mD srv  update_slots: run slots completed
[0m[34m1.10.735.430[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.10.735.430[0m [33mD que    start_loop: processing new tasks
[0m[34m1.10.735.433[0m [33mD que    start_loop: processing task, id = 13
[0m[34m1.10.735.433[0m [33mD que    start_loop: update slots
[0m[34m1.10.735.434[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.10.735.435[0m [33mD que          post: new task, id = 14, front = 0
[0m[34m1.10.735.436[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 31
[0m[34m1.10.735.463[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.10.735.522[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.023 ms
[34m1.10.735.541[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m1.10.735.548[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.10.736.260[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.10.736.537[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.987 ms
[34m1.10.741.761[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.222 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.222 ms
[34m1.10.742.076[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.203 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.10.742.077[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.207 ms
[0m[34m1.10.742.185[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    303 (   1.000) ' in'
[0m[34m1.10.742.186[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    328 (   0.000) ' "'
[0m[34m1.10.742.186[0m [33mD  - seq_id 0, draft candidate   2, pos   0:    348 (   0.000) ' *'
[0m[34m1.10.742.204[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 12)
[34m1.10.742.207[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m1.10.742.286[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.10.742.424[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.216 ms
[34m1.10.744.824[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.399 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.399 ms
[34m1.10.745.056[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.147 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.10.745.057[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.002 ms, set_logits=0.150 ms
[0m[34m1.10.745.155[0m [33mD  - seq_id 0, draft candidate   0, pos   1:   6681 (   0.555) ' exactly'
[0m[34m1.10.745.157[0m [33mD  - seq_id 0, draft candidate   1, pos   1:    799 (   0.397) ' one'
[0m[34m1.10.745.157[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    348 (   0.022) ' *'
[0m[34m1.10.745.158[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 49, call_count = 12, gen = 2
[0m[34m1.10.745.159[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.721 ms
[34m1.10.745.288[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=424, #tokens=49, #draft=2, pos_next=49
[0m[34m1.10.745.290[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.10.745.291[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.10.745.291[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.10.745.292[0m [33mD set_embeddings: value = 0
[0m[34m1.10.745.309[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 12)
[34m1.10.745.311[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m1.11.890.976[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.11.898.977[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1153.662 ms
[34m1.12.664.041[0m [32mI [0m[MTP-DIAG] decode D2H: total=765.054 ms, logits=765.024 ms (3 outputs x 248320 vocab), pre_norm=0.030 ms
[34m1.12.664.049[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1918.755 ms (n_tokens=3)
[34m1.12.664.084[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.034 ms
[34m1.12.664.090[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m1.12.664.123[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.12.664.191[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.030 ms
[34m1.12.664.226[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.034 ms
[34m1.12.664.234[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m1.14.052.127[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.14.052.390[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1388.154 ms
[34m1.14.052.394[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.14.052.397[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1388.305 ms (n_tokens=3)
[0m[34m1.14.678.470[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.067 ms
[0m[34m1.14.678.480[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.004 ms
[0m[34m1.14.678.483[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m1.14.678.489[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2014.404 ms
[34m1.14.678.931[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.152 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.14.678.934[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.159 ms
[0m[34m1.14.679.182[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.128 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.14.679.183[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.000 ms, set_logits=0.131 ms
[0m[34m1.14.679.380[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.14.679.381[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m1.14.679.474[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.702 ms (n_draft=2)
[34m1.14.679.482[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=799, ids.size=3, n_draft=2
[0m[34m1.14.679.715[0m [33mD res          send: sending result for task id = 0
[0m[34m1.14.679.716[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.14.679.718[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 33, n_remaining = 31, next token:   303 ' in'
[0m[34m1.14.679.719[0m [33mD res          send: sending result for task id = 0
[0m[34m1.14.679.719[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.14.679.720[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 34, n_remaining = 30, next token:  6681 ' exactly'
[0m[34m1.14.679.720[0m [33mD res          send: sending result for task id = 0
[0m[34m1.14.679.720[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.14.679.721[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 35, n_remaining = 29, next token:   799 ' one'
[0m[34m1.14.679.721[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 52
[0m[34m1.14.679.722[0m [33mD srv  update_slots: run slots completed
[0m[34m1.14.679.723[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.14.679.723[0m [33mD que    start_loop: processing new tasks
[0m[34m1.14.679.726[0m [33mD que    start_loop: processing task, id = 14
[0m[34m1.14.679.727[0m [33mD que    start_loop: update slots
[0m[34m1.14.679.727[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.14.679.728[0m [33mD que          post: new task, id = 15, front = 0
[0m[34m1.14.679.730[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 28
[0m[34m1.14.679.760[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.14.679.820[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.025 ms
[34m1.14.679.839[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m1.14.679.845[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m1.14.679.983[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.14.680.162[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.316 ms
[34m1.14.684.801[0m [32mI [0m[MTP-DIAG] decode D2H: total=4.637 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=4.637 ms
[34m1.14.685.092[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.178 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.14.685.095[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.183 ms
[0m[34m1.14.686.371[0m [33mD  - seq_id 0, draft candidate   0, pos   0:  11316 (   0.999) ' sentence'
[0m[34m1.14.686.375[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    318 (   0.001) ' ('
[0m[34m1.14.686.375[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   2600 (   0.000) '/s'
[0m[34m1.14.686.396[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 13)
[34m1.14.686.401[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m1.14.686.660[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.14.686.823[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.422 ms
[34m1.14.689.209[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.384 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.383 ms
[34m1.14.689.450[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.151 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.14.689.452[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.155 ms
[0m[34m1.14.689.550[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    198 (   0.940) '
'
[0m[34m1.14.689.551[0m [33mD  - seq_id 0, draft candidate   1, pos   1:     13 (   0.039) '.'
[0m[34m1.14.689.551[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    318 (   0.016) ' ('
[0m[34m1.14.689.553[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 52, call_count = 13, gen = 2
[0m[34m1.14.689.554[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.822 ms
[34m1.14.689.695[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=799, #tokens=52, #draft=2, pos_next=52
[0m[34m1.14.689.697[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.14.689.698[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.14.689.698[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.14.689.698[0m [33mD set_embeddings: value = 0
[0m[34m1.14.689.715[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 13)
[34m1.14.689.718[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m1.15.826.375[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.15.834.310[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1144.590 ms
[34m1.16.598.535[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.216 ms, logits=764.187 ms (3 outputs x 248320 vocab), pre_norm=0.029 ms
[34m1.16.598.543[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1908.843 ms (n_tokens=3)
[34m1.16.598.580[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.036 ms
[34m1.16.598.586[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.004 ms (40.000 KiB)
[0m[34m1.16.598.624[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.16.598.694[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.030 ms
[34m1.16.598.716[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m1.16.598.749[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.032 ms, reused=1
[34m1.17.989.626[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.17.989.892[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1391.139 ms
[34m1.17.989.895[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.17.989.899[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1391.309 ms (n_tokens=3)
[0m[34m1.18.615.385[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 625.483 ms
[0m[34m1.18.615.389[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.001 ms
[0m[34m1.18.615.392[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m1.18.615.397[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2016.816 ms
[34m1.18.615.842[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.157 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.18.615.843[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.162 ms
[0m[34m1.18.616.084[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.120 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.18.616.085[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.122 ms
[0m[34m1.18.616.283[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.18.616.284[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m1.18.616.373[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.695 ms (n_draft=2)
[34m1.18.616.383[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=256, ids.size=3, n_draft=2
[0m[34m1.18.616.599[0m [33mD res          send: sending result for task id = 0
[0m[34m1.18.616.600[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.18.616.601[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 36, n_remaining = 28, next token: 11316 ' sentence'
[0m[34m1.18.616.603[0m [33mD res          send: sending result for task id = 0
[0m[34m1.18.616.603[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.18.616.603[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 37, n_remaining = 27, next token:   198 '
'
[0m[34m1.18.616.604[0m [33mD res          send: sending result for task id = 0
[0m[34m1.18.616.604[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.18.616.605[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 38, n_remaining = 26, next token:   256 '  '
[0m[34m1.18.616.605[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 55
[0m[34m1.18.616.605[0m [33mD srv  update_slots: run slots completed
[0m[34m1.18.616.606[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.18.616.606[0m [33mD que    start_loop: processing new tasks
[0m[34m1.18.616.609[0m [33mD que    start_loop: processing task, id = 15
[0m[34m1.18.616.610[0m [33mD que    start_loop: update slots
[0m[34m1.18.616.610[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.18.616.611[0m [33mD que          post: new task, id = 16, front = 0
[0m[34m1.18.616.613[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 25
[0m[34m1.18.616.645[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.18.616.704[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m1.18.616.724[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m1.18.616.730[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.006 ms, reused=1
[34m1.18.616.877[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.18.617.038[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.308 ms
[34m1.18.622.277[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.237 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.237 ms
[34m1.18.622.568[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.180 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.18.622.569[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.182 ms
[0m[34m1.18.622.664[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    471 (   1.000) ' -'
[0m[34m1.18.625.628[0m [33mD  - seq_id 0, draft candidate   1, pos   0:  38622 (   0.000) ' Goal'
[0m[34m1.18.625.631[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   2972 (   0.000) ' **'
[0m[34m1.18.625.658[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 14)
[34m1.18.625.662[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m1.18.625.757[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.18.625.917[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.255 ms
[34m1.18.628.309[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.390 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.390 ms
[34m1.18.628.544[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.146 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.18.628.545[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.148 ms
[0m[34m1.18.628.644[0m [33mD  - seq_id 0, draft candidate   0, pos   1:   2972 (   0.993) ' **'
[0m[34m1.18.628.645[0m [33mD  - seq_id 0, draft candidate   1, pos   1:  38622 (   0.005) ' Goal'
[0m[34m1.18.628.804[0m [33mD  - seq_id 0, draft candidate   2, pos   1:   5141 (   0.001) ' Key'
[0m[34m1.18.628.808[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 55, call_count = 14, gen = 2
[0m[34m1.18.628.809[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 12.193 ms
[34m1.18.628.937[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=256, #tokens=55, #draft=2, pos_next=55
[0m[34m1.18.628.939[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.18.628.941[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.18.628.941[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.18.628.941[0m [33mD set_embeddings: value = 0
[0m[34m1.18.628.962[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 14)
[34m1.18.628.966[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.004 ms, reused=1
[34m1.19.769.962[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.19.777.899[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1148.929 ms
[34m1.20.541.049[0m [32mI [0m[MTP-DIAG] decode D2H: total=763.140 ms, logits=763.110 ms (3 outputs x 248320 vocab), pre_norm=0.029 ms
[34m1.20.541.057[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1912.114 ms (n_tokens=3)
[34m1.20.541.093[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.037 ms
[34m1.20.541.100[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.004 ms (40.000 KiB)
[0m[34m1.20.541.136[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.20.541.201[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.028 ms
[34m1.20.541.223[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.021 ms
[34m1.20.541.231[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m1.21.936.492[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.21.936.770[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1395.534 ms
[34m1.21.936.774[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.21.936.779[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1395.676 ms (n_tokens=3)
[0m[34m1.22.562.574[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 625.792 ms
[0m[34m1.22.562.578[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.000 ms
[0m[34m1.22.562.581[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m1.22.562.586[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2021.491 ms
[34m1.22.563.029[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.154 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.22.563.031[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.159 ms
[0m[34m1.22.563.270[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.120 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.22.563.272[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.000 ms, set_logits=0.123 ms
[0m[34m1.22.563.498[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.22.563.499[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m1.22.563.615[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.747 ms (n_draft=2)
[34m1.22.563.623[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=38663, ids.size=3, n_draft=2
[0m[34m1.22.563.850[0m [33mD res          send: sending result for task id = 0
[0m[34m1.22.563.850[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.22.563.852[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 39, n_remaining = 25, next token:   471 ' -'
[0m[34m1.22.563.853[0m [33mD res          send: sending result for task id = 0
[0m[34m1.22.563.853[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.22.563.854[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 40, n_remaining = 24, next token:  2972 ' **'
[0m[34m1.22.566.766[0m [33mD res          send: sending result for task id = 0
[0m[34m1.22.566.768[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.22.566.770[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 41, n_remaining = 23, next token: 38663 'Goal'
[0m[34m1.22.566.770[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 58
[0m[34m1.22.566.771[0m [33mD srv  update_slots: run slots completed
[0m[34m1.22.566.772[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.22.566.772[0m [33mD que    start_loop: processing new tasks
[0m[34m1.22.566.775[0m [33mD que    start_loop: processing task, id = 16
[0m[34m1.22.566.776[0m [33mD que    start_loop: update slots
[0m[34m1.22.566.776[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.22.566.777[0m [33mD que          post: new task, id = 17, front = 0
[0m[34m1.22.566.779[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 22
[0m[34m1.22.566.810[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.22.566.869[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.023 ms
[34m1.22.566.889[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m1.22.566.894[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m1.22.567.199[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.22.567.383[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.488 ms
[34m1.22.572.509[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.124 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.124 ms
[34m1.22.572.801[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.177 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.22.572.803[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.180 ms
[0m[34m1.22.572.900[0m [33mD  - seq_id 0, draft candidate   0, pos   0:  64700 (   1.000) ':**'
[0m[34m1.22.572.902[0m [33mD  - seq_id 0, draft candidate   1, pos   0:     25 (   0.000) ':'
[0m[34m1.22.573.004[0m [33mD  - seq_id 0, draft candidate   2, pos   0: 245342 (   0.000) '：**'
[0m[34m1.22.573.020[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 15)
[34m1.22.573.025[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m1.22.573.103[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.22.573.246[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.220 ms
[34m1.22.575.647[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.400 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.400 ms
[34m1.22.575.865[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.130 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.22.575.867[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.133 ms
[0m[34m1.22.576.057[0m [33mD  - seq_id 0, draft candidate   0, pos   1:  11680 (   0.507) ' Clear'
[0m[34m1.22.576.147[0m [33mD  - seq_id 0, draft candidate   1, pos   1:  51612 (   0.132) ' Clearly'
[0m[34m1.22.576.148[0m [33mD  - seq_id 0, draft candidate   2, pos   1:  79091 (   0.127) ' Explain'
[0m[34m1.22.576.149[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 58, call_count = 15, gen = 2
[0m[34m1.22.576.150[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.369 ms
[34m1.22.576.273[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=38663, #tokens=58, #draft=2, pos_next=58
[0m[34m1.22.576.274[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.22.576.275[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.22.576.275[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.22.576.276[0m [33mD set_embeddings: value = 0
[0m[34m1.22.576.293[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 15)
[34m1.22.576.296[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m1.23.714.440[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.23.722.490[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1146.191 ms
[34m1.24.488.188[0m [32mI [0m[MTP-DIAG] decode D2H: total=765.690 ms, logits=765.660 ms (3 outputs x 248320 vocab), pre_norm=0.029 ms
[34m1.24.488.197[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1911.919 ms (n_tokens=3)
[34m1.24.488.234[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.036 ms
[34m1.24.488.240[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m1.24.488.275[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.24.488.340[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.027 ms
[34m1.24.488.364[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.023 ms
[34m1.24.488.372[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m1.25.877.294[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.25.877.567[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1389.191 ms
[34m1.25.877.571[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.25.877.576[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1389.333 ms (n_tokens=3)
[0m[34m1.26.503.186[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 625.607 ms
[0m[34m1.26.503.192[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.001 ms
[0m[34m1.26.503.194[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m1.26.503.200[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2014.964 ms
[34m1.26.503.638[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.155 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.26.503.639[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.160 ms
[0m[34m1.26.503.882[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.120 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.26.503.883[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.000 ms, set_logits=0.123 ms
[0m[34m1.26.503.979[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.502 ms (n_draft=2)
[34m1.26.503.987[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=38563, ids.size=2, n_draft=2
[0m[34m1.26.504.205[0m [33mD res          send: sending result for task id = 0
[0m[34m1.26.504.206[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.26.504.209[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 42, n_remaining = 22, next token: 64700 ':**'
[0m[34m1.26.507.065[0m [33mD res          send: sending result for task id = 0
[0m[34m1.26.507.067[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.26.507.068[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 43, n_remaining = 21, next token: 38563 ' Capture'
[0m[34m1.26.507.069[0m [33mD slot update_slots: id  0 | task 0 | accepted 1/2 draft tokens, new n_tokens = 60
[0m[34m1.26.507.069[0m [33mD srv  update_slots: run slots completed
[0m[34m1.26.507.070[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.26.507.070[0m [33mD que    start_loop: processing new tasks
[0m[34m1.26.507.073[0m [33mD que    start_loop: processing task, id = 17
[0m[34m1.26.507.073[0m [33mD que    start_loop: update slots
[0m[34m1.26.507.074[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.26.507.075[0m [33mD que          post: new task, id = 18, front = 0
[0m[34m1.26.507.076[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 20
[0m[34m1.26.507.105[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.26.507.166[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m1.26.507.186[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m1.26.507.192[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.26.507.496[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.26.507.697[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.505 ms
[34m1.26.513.476[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.776 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.775 ms
[34m1.26.513.814[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.206 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.26.513.815[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.006 ms, set_logits=0.210 ms
[0m[34m1.26.513.918[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    279 (   0.762) ' the'
[0m[34m1.26.513.919[0m [33mD  - seq_id 0, draft candidate   1, pos   0:     11 (   0.153) ','
[0m[34m1.26.513.920[0m [33mD  - seq_id 0, draft candidate   2, pos   0:    264 (   0.036) ' a'
[0m[34m1.26.513.937[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 16)
[34m1.26.513.942[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m1.26.514.020[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.26.514.176[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.234 ms
[34m1.26.516.573[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.396 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.395 ms
[34m1.26.516.813[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.151 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.26.516.814[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.154 ms
[0m[34m1.26.517.008[0m [33mD  - seq_id 0, draft candidate   0, pos   1:  26599 (   0.524) ' essence'
[0m[34m1.26.517.049[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   6007 (   0.324) ' core'
[0m[34m1.26.517.142[0m [33mD  - seq_id 0, draft candidate   2, pos   1:  15346 (   0.063) ' fundamental'
[0m[34m1.26.517.144[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 60, call_count = 16, gen = 2
[0m[34m1.26.517.145[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 10.067 ms
[34m1.26.517.276[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=38563, #tokens=60, #draft=2, pos_next=60
[0m[34m1.26.517.278[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.26.517.280[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.26.517.281[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.26.517.281[0m [33mD set_embeddings: value = 0
[0m[34m1.26.517.299[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 16)
[34m1.26.517.303[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m1.27.658.460[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.27.666.387[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1149.082 ms
[34m1.28.430.952[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.556 ms, logits=764.529 ms (3 outputs x 248320 vocab), pre_norm=0.026 ms
[34m1.28.430.960[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1913.677 ms (n_tokens=3)
[34m1.28.430.996[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.035 ms
[34m1.28.431.002[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m1.28.431.036[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.28.431.100[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.028 ms
[34m1.28.431.126[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.025 ms
[34m1.28.431.160[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.032 ms, reused=1
[34m1.29.823.879[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.29.824.152[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1392.988 ms
[34m1.29.824.155[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.29.824.159[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1393.154 ms (n_tokens=3)
[0m[34m1.30.451.011[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.850 ms
[0m[34m1.30.451.015[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.000 ms
[0m[34m1.30.451.018[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m1.30.451.024[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2020.026 ms
[34m1.30.451.463[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.153 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.30.451.465[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.002 ms, set_logits=0.159 ms
[0m[34m1.30.451.714[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.126 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.30.451.715[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.128 ms
[0m[34m1.30.451.922[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.107 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.30.451.923[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.000 ms, set_logits=0.110 ms
[0m[34m1.30.452.044[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.740 ms (n_draft=2)
[34m1.30.452.052[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=28299, ids.size=3, n_draft=2
[0m[34m1.30.452.271[0m [33mD res          send: sending result for task id = 0
[0m[34m1.30.452.272[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.30.452.274[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 44, n_remaining = 20, next token:   279 ' the'
[0m[34m1.30.452.275[0m [33mD res          send: sending result for task id = 0
[0m[34m1.30.452.275[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.30.452.275[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 45, n_remaining = 19, next token: 26599 ' essence'
[0m[34m1.30.455.170[0m [33mD res          send: sending result for task id = 0
[0m[34m1.30.455.171[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.30.455.172[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 46, n_remaining = 18, next token: 28299 ' accurately'
[0m[34m1.30.455.172[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 63
[0m[34m1.30.455.173[0m [33mD srv  update_slots: run slots completed
[0m[34m1.30.455.173[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.30.455.173[0m [33mD que    start_loop: processing new tasks
[0m[34m1.30.455.176[0m [33mD que    start_loop: processing task, id = 18
[0m[34m1.30.455.177[0m [33mD que    start_loop: update slots
[0m[34m1.30.455.177[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.30.455.178[0m [33mD que          post: new task, id = 19, front = 0
[0m[34m1.30.455.179[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 17
[0m[34m1.30.455.206[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.30.455.266[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.025 ms
[34m1.30.455.290[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.023 ms
[34m1.30.455.296[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.30.455.954[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.30.456.128[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.831 ms
[34m1.30.461.318[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.188 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.188 ms
[34m1.30.461.615[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.185 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.30.461.617[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.188 ms
[0m[34m1.30.461.715[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    321 (   0.527) ' and'
[0m[34m1.30.461.815[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   1345 (   0.301) ' while'
[0m[34m1.30.461.818[0m [33mD  - seq_id 0, draft candidate   2, pos   0:     11 (   0.147) ','
[0m[34m1.30.461.842[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 17)
[34m1.30.461.847[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m1.30.461.948[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.30.462.113[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.265 ms
[34m1.30.464.497[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.383 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.383 ms
[34m1.30.464.723[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.134 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.30.464.724[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.137 ms
[0m[34m1.30.464.886[0m [33mD  - seq_id 0, draft candidate   0, pos   1:   3413 (   0.945) ' conc'
[0m[34m1.30.464.975[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   9077 (   0.035) ' clearly'
[0m[34m1.30.465.056[0m [33mD  - seq_id 0, draft candidate   2, pos   1:  12310 (   0.011) ' compreh'
[0m[34m1.30.465.057[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 63, call_count = 17, gen = 2
[0m[34m1.30.465.059[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.877 ms
[34m1.30.465.180[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=28299, #tokens=63, #draft=2, pos_next=63
[0m[34m1.30.465.182[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.30.465.183[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.30.465.183[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.30.465.183[0m [33mD set_embeddings: value = 0
[0m[34m1.30.465.201[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 17)
[34m1.30.465.205[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m1.31.605.908[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.31.613.948[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1148.741 ms
[34m1.32.378.166[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.210 ms, logits=764.171 ms (3 outputs x 248320 vocab), pre_norm=0.038 ms
[34m1.32.378.174[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1912.990 ms (n_tokens=3)
[34m1.32.378.212[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.037 ms
[34m1.32.378.218[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m1.32.378.251[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.32.378.321[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.032 ms
[34m1.32.378.341[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m1.32.378.349[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m1.33.773.760[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.33.774.042[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1395.689 ms
[34m1.33.774.046[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.33.774.051[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1395.830 ms (n_tokens=3)
[0m[34m1.34.400.283[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.227 ms
[0m[34m1.34.400.291[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.003 ms
[0m[34m1.34.400.294[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m1.34.400.299[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2022.086 ms
[34m1.34.400.736[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.159 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.34.400.738[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.002 ms, set_logits=0.164 ms
[0m[34m1.34.400.864[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.293 ms (n_draft=2)
[34m1.34.400.871[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=11, ids.size=1, n_draft=2
[0m[34m1.34.401.098[0m [33mD res          send: sending result for task id = 0
[0m[34m1.34.401.099[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.34.401.101[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 47, n_remaining = 17, next token:    11 ','
[0m[34m1.34.401.102[0m [33mD slot update_slots: id  0 | task 0 | accepted 0/2 draft tokens, new n_tokens = 64
[0m[34m1.34.401.102[0m [33mD srv  update_slots: run slots completed
[0m[34m1.34.401.103[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.34.401.103[0m [33mD que    start_loop: processing new tasks
[0m[34m1.34.401.106[0m [33mD que    start_loop: processing task, id = 19
[0m[34m1.34.401.107[0m [33mD que    start_loop: update slots
[0m[34m1.34.401.107[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.34.401.108[0m [33mD que          post: new task, id = 20, front = 0
[0m[34m1.34.401.109[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 16
[0m[34m1.34.401.137[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.34.401.198[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m1.34.401.220[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.021 ms
[34m1.34.401.226[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.34.401.643[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.34.401.821[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.594 ms
[34m1.34.406.452[0m [32mI [0m[MTP-DIAG] decode D2H: total=4.628 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=4.628 ms
[34m1.34.406.751[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.188 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.34.406.753[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.191 ms
[0m[34m1.34.406.851[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   3413 (   0.992) ' conc'
[0m[34m1.34.406.853[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   9077 (   0.006) ' clearly'
[0m[34m1.34.407.747[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   4777 (   0.001) ' simply'
[0m[34m1.34.407.765[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 18)
[34m1.34.407.769[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m1.34.407.848[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.34.407.994[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.225 ms
[34m1.34.410.398[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.403 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.403 ms
[34m1.34.410.617[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.129 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.34.410.618[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.132 ms
[0m[34m1.34.410.715[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    284 (   1.000) 'is'
[0m[34m1.34.410.716[0m [33mD  - seq_id 0, draft candidate   1, pos   1:    375 (   0.000) 'ist'
[0m[34m1.34.410.817[0m [33mD  - seq_id 0, draft candidate   2, pos   1:  63421 (   0.000) 'uously'
[0m[34m1.34.410.819[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 64, call_count = 18, gen = 2
[0m[34m1.34.410.820[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.709 ms
[34m1.34.410.942[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=11, #tokens=64, #draft=2, pos_next=64
[0m[34m1.34.410.944[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.34.410.945[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.34.410.945[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.34.410.945[0m [33mD set_embeddings: value = 0
[0m[34m1.34.410.963[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 18)
[34m1.34.410.965[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m1.35.547.497[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.35.555.376[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1144.408 ms
[34m1.36.319.194[0m [32mI [0m[MTP-DIAG] decode D2H: total=763.809 ms, logits=763.779 ms (3 outputs x 248320 vocab), pre_norm=0.029 ms
[34m1.36.319.202[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1908.255 ms (n_tokens=3)
[34m1.36.319.237[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.034 ms
[34m1.36.319.243[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.004 ms (40.000 KiB)
[0m[34m1.36.319.283[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.36.319.353[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.032 ms
[34m1.36.319.399[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.046 ms
[34m1.36.319.408[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m1.37.716.792[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.37.717.056[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1397.643 ms
[34m1.37.717.060[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.37.717.065[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1397.819 ms (n_tokens=3)
[0m[34m1.38.343.770[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.701 ms
[0m[34m1.38.343.780[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.003 ms
[0m[34m1.38.343.783[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m1.38.343.790[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2024.552 ms
[34m1.38.344.224[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.152 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.38.344.226[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.157 ms
[0m[34m1.38.344.483[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.130 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.38.344.484[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.002 ms, set_logits=0.131 ms
[0m[34m1.38.344.705[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.125 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.38.344.706[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.126 ms
[0m[34m1.38.344.825[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.761 ms (n_draft=2)
[34m1.38.344.834[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=943, ids.size=3, n_draft=2
[0m[34m1.38.345.058[0m [33mD res          send: sending result for task id = 0
[0m[34m1.38.345.059[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.38.345.061[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 48, n_remaining = 16, next token:  3413 ' conc'
[0m[34m1.38.345.062[0m [33mD res          send: sending result for task id = 0
[0m[34m1.38.345.062[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.38.345.062[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 49, n_remaining = 15, next token:   284 'is'
[0m[34m1.38.345.070[0m [33mD res          send: sending result for task id = 0
[0m[34m1.38.345.070[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.38.345.070[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 50, n_remaining = 14, next token:   943 'ely'
[0m[34m1.38.345.071[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 67
[0m[34m1.38.345.071[0m [33mD srv  update_slots: run slots completed
[0m[34m1.38.345.072[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.38.345.072[0m [33mD que    start_loop: processing new tasks
[0m[34m1.38.345.075[0m [33mD que    start_loop: processing task, id = 20
[0m[34m1.38.345.076[0m [33mD que    start_loop: update slots
[0m[34m1.38.345.076[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.38.345.077[0m [33mD que          post: new task, id = 21, front = 0
[0m[34m1.38.345.078[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 13
[0m[34m1.38.345.108[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.38.345.169[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.023 ms
[34m1.38.345.189[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m1.38.345.195[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.38.350.260[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.38.350.444[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 5.247 ms
[34m1.38.355.484[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.039 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.037 ms
[34m1.38.355.803[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.204 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.38.355.805[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.208 ms
[0m[34m1.38.355.909[0m [33mD  - seq_id 0, draft candidate   0, pos   0:     11 (   1.000) ','
[0m[34m1.38.355.911[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    271 (   0.000) '

'
[0m[34m1.38.355.911[0m [33mD  - seq_id 0, draft candidate   2, pos   0:    321 (   0.000) ' and'
[0m[34m1.38.355.930[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 19)
[34m1.38.355.933[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m1.38.356.006[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.38.356.157[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.223 ms
[34m1.38.358.551[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.393 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.393 ms
[34m1.38.358.793[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.152 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.38.358.794[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.002 ms, set_logits=0.154 ms
[0m[34m1.38.358.894[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    321 (   0.999) ' and'
[0m[34m1.38.358.895[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   1345 (   0.001) ' while'
[0m[34m1.38.358.899[0m [33mD  - seq_id 0, draft candidate   2, pos   1:   1973 (   0.000) ' without'
[0m[34m1.38.358.900[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 67, call_count = 19, gen = 2
[0m[34m1.38.358.902[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 13.820 ms
[34m1.38.359.035[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=943, #tokens=67, #draft=2, pos_next=67
[0m[34m1.38.359.036[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.38.359.038[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.38.359.038[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.38.359.039[0m [33mD set_embeddings: value = 0
[0m[34m1.38.359.057[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 19)
[34m1.38.359.060[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m1.39.497.862[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.39.505.872[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1146.810 ms
[34m1.40.270.789[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.911 ms, logits=764.891 ms (3 outputs x 248320 vocab), pre_norm=0.019 ms
[34m1.40.270.795[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1911.755 ms (n_tokens=3)
[34m1.40.270.830[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.034 ms
[34m1.40.270.835[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m1.40.270.868[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.40.270.936[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.031 ms
[34m1.40.270.969[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.034 ms
[34m1.40.270.978[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m1.41.660.822[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.41.661.094[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1390.113 ms
[34m1.41.661.098[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.41.661.102[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1390.265 ms (n_tokens=3)
[0m[34m1.42.286.836[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 625.729 ms
[0m[34m1.42.286.844[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.003 ms
[0m[34m1.42.286.846[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m1.42.286.852[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2016.021 ms
[34m1.42.287.296[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.155 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.42.287.297[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.161 ms
[0m[34m1.42.287.537[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.119 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.42.287.538[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.121 ms
[0m[34m1.42.287.742[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.110 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.42.287.744[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.112 ms
[0m[34m1.42.287.842[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.708 ms (n_draft=2)
[34m1.42.287.850[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=2528, ids.size=3, n_draft=2
[0m[34m1.42.288.065[0m [33mD res          send: sending result for task id = 0
[0m[34m1.42.288.066[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.42.288.068[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 51, n_remaining = 13, next token:    11 ','
[0m[34m1.42.288.069[0m [33mD res          send: sending result for task id = 0
[0m[34m1.42.288.069[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.42.288.070[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 52, n_remaining = 12, next token:   321 ' and'
[0m[34m1.42.288.070[0m [33mD res          send: sending result for task id = 0
[0m[34m1.42.288.070[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.42.288.070[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 53, n_remaining = 11, next token:  2528 ' access'
[0m[34m1.42.288.071[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 70
[0m[34m1.42.288.071[0m [33mD srv  update_slots: run slots completed
[0m[34m1.42.288.072[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.42.288.072[0m [33mD que    start_loop: processing new tasks
[0m[34m1.42.288.074[0m [33mD que    start_loop: processing task, id = 21
[0m[34m1.42.288.075[0m [33mD que    start_loop: update slots
[0m[34m1.42.288.076[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.42.288.077[0m [33mD que          post: new task, id = 22, front = 0
[0m[34m1.42.288.078[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 10
[0m[34m1.42.288.105[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.42.288.164[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.023 ms
[34m1.42.288.184[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m1.42.288.189[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.42.288.513[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.42.288.686[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.496 ms
[34m1.42.293.250[0m [32mI [0m[MTP-DIAG] decode D2H: total=4.562 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=4.562 ms
[34m1.42.293.538[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.174 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.42.293.539[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.177 ms
[0m[34m1.42.296.646[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   6284 (   1.000) 'ibly'
[0m[34m1.42.296.651[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   3032 (   0.000) 'ively'
[0m[34m1.42.296.653[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   2752 (   0.000) 'ably'
[0m[34m1.42.296.674[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 20)
[34m1.42.296.679[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.004 ms, reused=1
[34m1.42.296.922[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.42.297.086[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.407 ms
[34m1.42.299.834[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.746 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.745 ms
[34m1.42.300.058[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.134 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.42.300.060[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.137 ms
[0m[34m1.42.300.148[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    271 (   0.976) '

'
[0m[34m1.42.300.150[0m [33mD  - seq_id 0, draft candidate   1, pos   1:     13 (   0.007) '.'
[0m[34m1.42.300.150[0m [33mD  - seq_id 0, draft candidate   2, pos   1:   1345 (   0.006) ' while'
[0m[34m1.42.300.151[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 70, call_count = 20, gen = 2
[0m[34m1.42.300.153[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 12.072 ms
[34m1.42.300.270[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=2528, #tokens=70, #draft=2, pos_next=70
[0m[34m1.42.300.272[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.42.300.272[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.42.300.273[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.42.300.273[0m [33mD set_embeddings: value = 0
[0m[34m1.42.300.289[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 20)
[34m1.42.300.292[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m1.43.436.813[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.43.444.542[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1144.248 ms
[34m1.44.209.502[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.953 ms, logits=764.921 ms (3 outputs x 248320 vocab), pre_norm=0.030 ms
[34m1.44.209.511[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1909.236 ms (n_tokens=3)
[34m1.44.209.547[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.035 ms
[34m1.44.209.553[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.004 ms (40.000 KiB)
[0m[34m1.44.209.586[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.44.209.653[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.030 ms
[34m1.44.209.677[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.023 ms
[34m1.44.209.712[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.034 ms, reused=1
[34m1.45.602.925[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.45.603.188[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1393.473 ms
[34m1.45.603.192[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.45.603.196[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1393.640 ms (n_tokens=3)
[0m[34m1.46.229.276[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.078 ms
[0m[34m1.46.229.280[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.000 ms
[0m[34m1.46.229.283[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m1.46.229.289[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2019.740 ms
[34m1.46.229.733[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.158 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.46.229.735[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.162 ms
[0m[34m1.46.229.977[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.119 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.46.229.978[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.121 ms
[0m[34m1.46.230.199[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.46.230.200[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.001 ms, set_logits=0.106 ms
[0m[34m1.46.230.313[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.744 ms (n_draft=2)
[34m1.46.230.321[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=17, ids.size=3, n_draft=2
[0m[34m1.46.230.539[0m [33mD res          send: sending result for task id = 0
[0m[34m1.46.230.540[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.46.230.542[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 54, n_remaining = 10, next token:  6284 'ibly'
[0m[34m1.46.230.543[0m [33mD res          send: sending result for task id = 0
[0m[34m1.46.230.543[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.46.230.543[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 55, n_remaining = 9, next token:   271 '

'
[0m[34m1.46.230.544[0m [33mD res          send: sending result for task id = 0
[0m[34m1.46.230.544[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.46.230.545[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 56, n_remaining = 8, next token:    17 '2'
[0m[34m1.46.230.545[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 73
[0m[34m1.46.230.545[0m [33mD srv  update_slots: run slots completed
[0m[34m1.46.230.546[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.46.230.546[0m [33mD que    start_loop: processing new tasks
[0m[34m1.46.230.549[0m [33mD que    start_loop: processing task, id = 22
[0m[34m1.46.230.550[0m [33mD que    start_loop: update slots
[0m[34m1.46.230.550[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.46.230.551[0m [33mD que          post: new task, id = 23, front = 0
[0m[34m1.46.230.553[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 7
[0m[34m1.46.230.582[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.46.230.648[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.028 ms
[34m1.46.230.668[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m1.46.230.674[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.46.231.064[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.46.231.232[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.557 ms
[34m1.46.236.269[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.036 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.035 ms
[34m1.46.236.562[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.179 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.46.236.563[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.183 ms
[0m[34m1.46.236.673[0m [33mD  - seq_id 0, draft candidate   0, pos   0:     13 (   0.997) '.'
[0m[34m1.46.236.674[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    271 (   0.002) '

'
[0m[34m1.46.236.675[0m [33mD  - seq_id 0, draft candidate   2, pos   0:     25 (   0.000) ':'
[0m[34m1.46.236.692[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 21)
[34m1.46.236.695[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m1.46.236.772[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.46.236.918[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.222 ms
[34m1.46.239.319[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.399 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.399 ms
[34m1.46.239.530[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.125 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.46.239.531[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.127 ms
[0m[34m1.46.239.617[0m [33mD  - seq_id 0, draft candidate   0, pos   1:    271 (   0.982) '

'
[0m[34m1.46.239.618[0m [33mD  - seq_id 0, draft candidate   1, pos   1:     15 (   0.004) '0'
[0m[34m1.46.239.619[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    220 (   0.004) ' '
[0m[34m1.46.239.620[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 73, call_count = 21, gen = 2
[0m[34m1.46.239.621[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 9.066 ms
[34m1.46.239.739[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=17, #tokens=73, #draft=2, pos_next=73
[0m[34m1.46.239.740[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.46.239.741[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.46.239.741[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.46.239.742[0m [33mD set_embeddings: value = 0
[0m[34m1.46.239.758[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 21)
[34m1.46.239.761[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m1.47.379.964[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.47.387.718[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1147.954 ms
[34m1.48.152.137[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.415 ms, logits=764.393 ms (3 outputs x 248320 vocab), pre_norm=0.020 ms
[34m1.48.152.144[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1912.401 ms (n_tokens=3)
[34m1.48.152.152[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.007 ms
[34m1.48.152.183[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m1.48.152.218[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.48.152.285[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.032 ms
[34m1.48.152.306[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.021 ms
[34m1.48.152.340[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.033 ms, reused=1
[34m1.49.548.371[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.49.548.642[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1396.297 ms
[34m1.49.548.646[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.49.548.650[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1396.465 ms (n_tokens=3)
[0m[34m1.50.175.720[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 627.064 ms
[0m[34m1.50.175.730[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.005 ms
[0m[34m1.50.175.733[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m1.50.175.738[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2023.584 ms
[34m1.50.176.182[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.152 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.50.176.183[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.156 ms
[0m[34m1.50.176.422[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.118 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.50.176.423[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.121 ms
[0m[34m1.50.176.535[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.513 ms (n_draft=2)
[34m1.50.176.544[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=220, ids.size=2, n_draft=2
[0m[34m1.50.176.768[0m [33mD res          send: sending result for task id = 0
[0m[34m1.50.176.769[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.50.176.772[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 57, n_remaining = 7, next token:    13 '.'
[0m[34m1.50.176.773[0m [33mD res          send: sending result for task id = 0
[0m[34m1.50.176.773[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.50.176.773[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 58, n_remaining = 6, next token:   220 ' '
[0m[34m1.50.176.774[0m [33mD slot update_slots: id  0 | task 0 | accepted 1/2 draft tokens, new n_tokens = 75
[0m[34m1.50.176.774[0m [33mD srv  update_slots: run slots completed
[0m[34m1.50.176.774[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.50.176.775[0m [33mD que    start_loop: processing new tasks
[0m[34m1.50.176.777[0m [33mD que    start_loop: processing task, id = 23
[0m[34m1.50.176.778[0m [33mD que    start_loop: update slots
[0m[34m1.50.176.778[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.50.176.779[0m [33mD que          post: new task, id = 24, front = 0
[0m[34m1.50.176.781[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 5
[0m[34m1.50.176.810[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.50.176.873[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.025 ms
[34m1.50.176.893[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.020 ms
[34m1.50.176.899[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.50.177.281[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.50.177.474[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.574 ms
[34m1.50.182.020[0m [32mI [0m[MTP-DIAG] decode D2H: total=4.544 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=4.544 ms
[34m1.50.182.302[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.171 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.50.182.304[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.174 ms
[0m[34m1.50.182.420[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   2972 (   1.000) ' **'
[0m[34m1.50.183.937[0m [33mD  - seq_id 0, draft candidate   1, pos   0:  27382 (   0.000) 'Ident'
[0m[34m1.50.184.080[0m [33mD  - seq_id 0, draft candidate   2, pos   0:  62366 (   0.000) ' Identify'
[0m[34m1.50.184.099[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 22)
[34m1.50.184.102[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m1.50.184.183[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.50.184.328[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.226 ms
[34m1.50.186.728[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.397 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.397 ms
[34m1.50.186.940[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.126 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.50.186.942[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.002 ms, set_logits=0.130 ms
[0m[34m1.50.187.031[0m [33mD  - seq_id 0, draft candidate   0, pos   1:  27382 (   0.995) 'Ident'
[0m[34m1.50.187.090[0m [33mD  - seq_id 0, draft candidate   1, pos   1:   1536 (   0.004) 'Key'
[0m[34m1.50.187.133[0m [33mD  - seq_id 0, draft candidate   2, pos   1:   1847 (   0.000) 'De'
[0m[34m1.50.187.134[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 75, call_count = 22, gen = 2
[0m[34m1.50.187.136[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 10.352 ms
[34m1.50.187.253[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=220, #tokens=75, #draft=2, pos_next=75
[0m[34m1.50.187.254[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.50.187.255[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.50.187.256[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.50.187.256[0m [33mD set_embeddings: value = 0
[0m[34m1.50.187.273[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 22)
[34m1.50.187.276[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m1.51.323.559[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.51.331.434[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1144.155 ms
[34m1.52.095.570[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.127 ms, logits=764.097 ms (3 outputs x 248320 vocab), pre_norm=0.029 ms
[34m1.52.095.579[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1908.321 ms (n_tokens=3)
[34m1.52.095.614[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.009 ms
[34m1.52.095.620[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m1.52.095.660[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.52.095.730[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.029 ms
[34m1.52.095.775[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.045 ms
[34m1.52.095.783[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.008 ms, reused=1
[34m1.53.486.900[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.53.487.148[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1391.362 ms
[34m1.53.487.151[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.53.487.154[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1391.531 ms (n_tokens=3)
[0m[34m1.54.113.391[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 626.234 ms
[0m[34m1.54.113.397[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.001 ms
[0m[34m1.54.113.399[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.001 ms
[0m[34m1.54.113.405[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2017.789 ms
[34m1.54.113.852[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.155 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.54.113.853[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.159 ms
[0m[34m1.54.114.100[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.126 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.54.114.101[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.129 ms
[0m[34m1.54.114.296[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.103 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.54.114.298[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m1.54.114.413[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.724 ms (n_draft=2)
[34m1.54.114.422[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=1386, ids.size=3, n_draft=2
[0m[34m1.54.114.644[0m [33mD res          send: sending result for task id = 0
[0m[34m1.54.114.644[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.54.114.646[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 59, n_remaining = 5, next token:  2972 ' **'
[0m[34m1.54.114.648[0m [33mD res          send: sending result for task id = 0
[0m[34m1.54.114.648[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.54.114.648[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 60, n_remaining = 4, next token: 27382 'Ident'
[0m[34m1.54.114.649[0m [33mD res          send: sending result for task id = 0
[0m[34m1.54.114.649[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.54.114.649[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 61, n_remaining = 3, next token:  1386 'ify'
[0m[34m1.54.114.650[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/2 draft tokens, new n_tokens = 78
[0m[34m1.54.114.650[0m [33mD srv  update_slots: run slots completed
[0m[34m1.54.114.651[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.54.114.651[0m [33mD que    start_loop: processing new tasks
[0m[34m1.54.114.654[0m [33mD que    start_loop: processing task, id = 24
[0m[34m1.54.114.655[0m [33mD que    start_loop: update slots
[0m[34m1.54.114.655[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.54.114.656[0m [33mD que          post: new task, id = 25, front = 0
[0m[34m1.54.114.658[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 2
[0m[34m1.54.114.687[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.54.114.747[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.024 ms
[34m1.54.114.767[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.019 ms
[34m1.54.114.773[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.005 ms, reused=1
[34m1.54.118.158[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.54.118.345[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 3.570 ms
[34m1.54.123.662[0m [32mI [0m[MTP-DIAG] decode D2H: total=5.316 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=5.314 ms
[34m1.54.123.949[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.171 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.54.123.950[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.175 ms
[0m[34m1.54.124.043[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   5141 (   0.994) ' Key'
[0m[34m1.54.124.157[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   9237 (   0.006) ' Core'
[0m[34m1.54.124.160[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   1536 (   0.000) 'Key'
[0m[34m1.54.124.181[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REUSED (total reused so far: 23)
[34m1.54.124.185[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.003 ms, reused=1
[34m1.54.124.455[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.54.124.614[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 0.427 ms
[34m1.54.127.012[0m [32mI [0m[MTP-DIAG] decode D2H: total=2.395 ms, logits=0.000 ms (1 outputs x 248320 vocab), pre_norm=2.395 ms
[34m1.54.127.246[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.145 ms, path=sampled_logits, n_vocab=248320
[0m[34m1.54.127.248[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.148 ms
[0m[34m1.54.127.348[0m [33mD  - seq_id 0, draft candidate   0, pos   1:  73182 (   0.966) ' Concepts'
[0m[34m1.54.127.553[0m [33mD  - seq_id 0, draft candidate   1, pos   1:  33027 (   0.021) ' Elements'
[0m[34m1.54.127.578[0m [33mD  - seq_id 0, draft candidate   2, pos   1:  32956 (   0.009) ' Components'
[0m[34m1.54.127.580[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 78, call_count = 23, gen = 2
[0m[34m1.54.127.582[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 12.921 ms
[34m1.54.127.718[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=1386, #tokens=78, #draft=2, pos_next=78
[0m[34m1.54.127.720[0m [33mD srv  update_slots: decoding batch, n_tokens = 3
[0m[34m1.54.127.721[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.54.127.721[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.54.127.722[0m [33mD set_embeddings: value = 0
[0m[34m1.54.127.742[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 23)
[34m1.54.127.746[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m1.55.268.302[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.55.276.209[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 1148.460 ms
[34m1.56.040.812[0m [32mI [0m[MTP-DIAG] decode D2H: total=764.596 ms, logits=764.572 ms (3 outputs x 248320 vocab), pre_norm=0.023 ms
[34m1.56.040.818[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 1913.094 ms (n_tokens=3)
[34m1.56.040.853[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.034 ms
[34m1.56.040.859[0m [33mD [MTP-DIAG] MTP process: get_embeddings_pre_norm + memcpy: 0.003 ms (40.000 KiB)
[0m[34m1.56.040.893[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph REBUILD (ubatch.n_tokens=3, n_outputs=0)
[34m1.56.040.974[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph build time: 0.044 ms
[34m1.56.040.996[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph alloc time: 0.021 ms
[34m1.56.041.004[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph set inputs time: 0.007 ms, reused=1
[34m1.57.438.651[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m1.57.438.948[0m [32mI [0m[MTP-DIAG] [ctx_dft] graph compute time: 1397.938 ms
[34m1.57.438.952[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.000 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m1.57.438.958[0m [33mD [MTP-DIAG] MTP process: llama_decode(ctx_dft): 1398.096 ms (n_tokens=3)
[0m[34m1.58.066.314[0m [33mD [MTP-DIAG] verify embd read seq=0 row=0/2: 627.353 ms
[0m[34m1.58.066.321[0m [33mD [MTP-DIAG] verify embd read seq=0 row=1/2: 0.003 ms
[0m[34m1.58.066.324[0m [33mD [MTP-DIAG] verify embd read seq=0 row=2/2: 0.000 ms
[0m[34m1.58.066.330[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 2025.474 ms
[34m1.58.066.773[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.159 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.58.066.775[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.165 ms
[0m[34m1.58.067.017[0m [33mD [MTP-DIAG] set_logits[idx=1]: 0.120 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.58.067.019[0m [33mD [MTP-DIAG] common_sampler_sample[idx=1]: synchronize=0.001 ms, set_logits=0.122 ms
[0m[34m1.58.067.219[0m [33mD [MTP-DIAG] set_logits[idx=2]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m1.58.067.220[0m [33mD [MTP-DIAG] common_sampler_sample[idx=2]: synchronize=0.000 ms, set_logits=0.109 ms
[0m[34m1.58.067.316[0m [32mI [0mslot update_slots: id  0 | task 0 | [MTP-DIAG] common_sampler_sample_and_accept_n: 0.711 ms (n_draft=2)
[34m1.58.067.326[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=314, ids.size=3, n_draft=2
[0m[34m1.58.067.544[0m [33mD res          send: sending result for task id = 0
[0m[34m1.58.067.545[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.58.067.547[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 62, n_remaining = 2, next token:  5141 ' Key'
[0m[34m1.58.067.548[0m [33mD res          send: sending result for task id = 0
[0m[34m1.58.067.549[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.58.067.549[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 63, n_remaining = 1, next token: 73182 ' Concepts'
[0m[34m1.58.067.550[0m [33mD res          send: sending result for task id = 0
[0m[34m1.58.067.551[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.58.067.551[0m [33mD slot process_toke: id  0 | task 0 | stopped by limit, n_decoded = 64, n_predict = 64
[0m[34m1.58.067.551[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 64, n_remaining = 0, next token:   314 ' of'
[0m[34m1.58.067.554[0m [32mI [0mslot print_timing: id  0 | task 0 | prompt eval time =    8743.80 ms /    18 tokens (  485.77 ms per token,     2.06 tokens per second)
[34m1.58.067.555[0m [32mI [0mslot print_timing: id  0 | task 0 |        eval time =   89659.54 ms /    64 tokens ( 1400.93 ms per token,     0.71 tokens per second)
[34m1.58.067.555[0m [32mI [0mslot print_timing: id  0 | task 0 |       total time =   98403.34 ms /    82 tokens
[34m1.58.067.557[0m [32mI [0mslot print_timing: id  0 | task 0 |    graphs reused =         23
[34m1.58.067.558[0m [32mI [0mslot print_timing: id  0 | task 0 | draft acceptance = 0.86957 (   40 accepted /    46 generated)
[34m1.58.070.648[0m [32mI [0mstatistics        draft-mtp: #calls(b,g,a) =    1     23     23, #gen drafts =     23, #acc drafts =    21, #gen tokens =     46, #acc tokens =    40, dur(b,g,a) = 0.014, 259.189, 0.037 ms
[34m1.58.070.832[0m [33mD res          send: sending result for task id = 0
[0m[34m1.58.070.832[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.58.070.834[0m [32mI [0mslot      release: id  0 | task 0 | stop processing: n_tokens = 81, truncated = 0
[34m1.58.070.888[0m [33mD slot        reset: id  0 | task 0 | 
[0m[34m1.58.070.891[0m [33mD slot update_slots: id  0 | task -1 | accepted 2/2 draft tokens, new n_tokens = 81
[0m[34m1.58.070.892[0m [33mD srv  update_slots: run slots completed
[0m[34m1.58.070.892[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.58.070.892[0m [33mD que    start_loop: processing new tasks
[0m[34m1.58.070.895[0m [33mD que    start_loop: processing task, id = 25
[0m[34m1.58.070.895[0m [33mD que    start_loop: update slots
[0m[34m1.58.070.895[0m [32mI [0msrv  update_slots: all slots are idle
[34m1.58.070.896[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.58.071.045[0m [33mD Parsed message: {"role":"assistant","content":"","reasoning_content":"Here's a thinking process:\n\n1.  **Analyze User Input:**\n   - **Topic:** Quantum computing\n   - **Constraint:** Explain it in exactly one sentence\n   - **Goal:** Capture the essence accurately, concisely, and accessibly\n\n2.  **Identify Key Concepts of"}
[0m[34m1.58.071.166[0m [33mD res  remove_waiti: remove task 0 from waiting list. current waiting = 1 (before remove)
[0m[34m1.58.071.170[0m [33mD srv          stop: all tasks already finished, no need to cancel
[0m[34m2.11.989.419[0m [33mD que    start_loop: processing new tasks
[0m[34m2.11.989.428[0m [33mD que    start_loop: terminate
[0m