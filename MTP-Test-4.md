[34m0.00.232.356[0m [32mI [0msrv    load_model: loading model '/home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf'
[34m0.00.232.421[0m [32mI [0mcommon_init_result: fitting params to device memory ...
[34m0.00.232.422[0m [32mI [0mcommon_init_result: (for bugs during this step try to reproduce them with -fit off, or provide --verbose logs if the bug only occurs with -fit on)
[34m0.00.232.429[0m [32mI [0mcommon_params_fit_impl: getting device memory data for initial parameters:
[34m0.00.273.470[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.273.492[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.273.524[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.273.524[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.273.526[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.273.530[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.273.530[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.273.531[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.273.531[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.273.531[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.273.531[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.273.532[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.273.532[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.273.533[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.273.533[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.273.534[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.273.534[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.273.534[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.273.545[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.273.545[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.273.546[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.273.546[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.273.546[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.273.546[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.273.547[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.273.548[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.273.549[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.273.549[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.273.550[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.273.550[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.273.550[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.273.550[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.273.550[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.273.551[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.273.551[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.273.551[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.273.551[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.273.551[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.273.552[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.273.552[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.291.121[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.295.586[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.312.400[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.312.402[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.312.402[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.312.402[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.312.403[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.312.404[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.312.404[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.312.405[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.312.405[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.312.405[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.312.406[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.312.406[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.312.408[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.312.408[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.312.409[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.312.409[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.312.409[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.312.411[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.312.413[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.312.415[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.312.866[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32572 MiB free
[34m0.00.386.513[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.401.901[0m [32mI [0mload: 0 unused tokens
[34m0.00.401.913[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.401.914[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.401.914[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.401.914[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.401.915[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.401.915[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.401.915[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.401.915[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.401.916[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.401.916[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.402.156[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.403.464[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.403.562[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.403.730[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.406.061[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.406.451[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.409.995[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.414.839[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.416.147[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.417.156[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.417.924[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.418.940[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.428.056[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.428.058[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.428.059[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.428.059[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.428.059[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.428.060[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.428.519[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.477.551[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.477.563[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.477.563[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.477.563[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.477.563[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.477.564[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.477.564[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.477.564[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.477.594[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.477.596[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.477.596[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.477.596[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.477.597[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.477.597[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.477.597[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.477.598[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.477.600[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.477.601[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.477.601[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.477.602[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.477.603[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.477.603[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.477.603[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.477.603[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.477.603[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.477.604[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.477.604[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.477.604[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.477.605[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.477.605[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.477.605[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.477.605[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.477.605[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.477.605[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.477.606[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.477.607[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.477.607[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.477.607[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.477.607[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.477.608[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.477.608[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.477.608[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.477.608[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.477.608[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.477.608[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.477.608[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.477.609[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.477.609[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.477.610[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.477.611[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.477.611[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.477.611[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.477.612[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.477.612[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.477.612[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.477.612[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.477.612[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.477.612[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.477.612[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.477.613[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.477.613[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.477.613[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.477.613[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.477.613[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.477.613[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.477.613[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.477.613[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.477.614[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.477.614[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.477.615[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.477.887[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.888[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.888[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.888[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.888[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.888[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.888[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.888[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.889[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.889[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.889[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.889[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.889[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.889[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.890[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.890[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.891[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.891[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.891[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.891[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.891[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.891[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.891[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.891[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.891[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.892[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.892[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.892[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.892[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.892[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.892[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.892[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.892[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.893[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.893[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.893[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.893[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.893[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.893[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.893[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.893[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.894[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.895[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.895[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.895[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.895[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.895[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.895[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.895[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.895[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.895[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.896[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.896[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.896[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.896[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.896[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.896[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.477.965[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.477.973[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.477.978[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.477.981[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.477.985[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.477.988[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.477.991[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.477.996[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.477.999[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.478.002[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.478.005[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.478.008[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.478.011[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.478.013[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.478.016[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.478.019[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.478.022[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.478.025[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.478.028[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.478.031[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.478.033[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.478.036[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.478.039[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.478.041[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.478.044[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.478.046[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.478.050[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.478.052[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.478.054[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.478.057[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.478.059[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.478.062[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.478.065[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.478.068[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.478.070[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.478.073[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.478.075[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.478.079[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.478.081[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.478.084[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.478.086[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.478.089[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.478.091[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.478.094[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.478.096[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.478.099[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.478.102[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.478.106[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.478.110[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.478.112[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.478.118[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.478.120[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.478.123[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.478.126[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.478.128[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.478.130[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.478.133[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.478.136[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.478.138[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.478.142[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.478.145[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.478.148[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.478.150[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.478.153[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.478.155[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.478.158[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.478.160[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.478.162[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.478.165[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.478.167[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.478.171[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.478.173[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.478.176[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.478.178[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.478.181[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.478.183[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.478.186[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.478.188[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.478.190[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.478.193[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.478.195[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.478.198[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.478.201[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.478.203[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.478.206[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.478.209[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.478.211[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.478.214[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.478.216[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.478.219[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.478.221[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.478.224[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.478.226[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.478.229[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.478.232[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.478.234[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.478.236[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.478.239[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.478.241[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.478.244[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.478.248[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.478.251[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.478.253[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.478.258[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.478.263[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.478.266[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.478.268[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.478.270[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.478.273[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.478.275[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.478.278[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.478.281[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.478.283[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.478.286[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.478.288[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.478.292[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.478.294[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.478.297[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.478.299[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.478.302[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.478.305[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.478.307[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.478.310[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.478.312[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.478.315[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.478.317[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.478.321[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.478.323[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.478.326[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.478.328[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.478.330[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.478.333[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.478.335[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.478.346[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.478.351[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.478.354[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.478.358[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.478.364[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.478.368[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.478.371[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.478.374[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.478.377[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.478.380[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.478.382[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.478.385[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.478.388[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.478.391[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.478.394[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.478.397[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.478.400[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.478.403[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.478.405[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.478.408[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.478.412[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.478.415[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.478.417[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.478.423[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.478.426[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.478.428[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.478.432[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.478.434[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.478.437[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.478.440[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.478.443[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.478.445[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.478.448[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.478.451[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.478.453[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.478.456[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.478.458[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.478.461[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.478.465[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.478.468[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.478.470[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.478.473[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.478.475[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.478.478[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.478.481[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.478.484[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.478.487[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.478.489[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.478.492[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.478.496[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.478.498[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.478.501[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.478.504[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.478.506[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.478.509[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.478.512[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.478.515[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.478.517[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.478.520[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.478.522[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.478.526[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.478.528[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.478.531[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.478.533[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.478.536[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.478.538[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.478.541[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.478.543[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.478.546[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.478.548[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.478.551[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.478.555[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.478.558[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.478.561[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.478.564[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.478.567[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.478.572[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.478.575[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.478.577[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.478.580[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.478.582[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.478.585[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.478.588[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.478.591[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.478.594[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.478.597[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.478.600[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.478.603[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.478.605[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.478.608[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.478.610[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.478.613[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.478.615[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.478.618[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.478.621[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.478.623[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.478.626[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.478.629[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.478.631[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.478.634[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.478.636[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.478.639[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.478.641[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.478.644[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.478.647[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.478.650[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.478.653[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.478.655[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.478.657[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.478.660[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.478.663[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.478.665[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.478.668[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.478.670[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.478.673[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.478.677[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.478.679[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.478.682[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.478.684[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.478.687[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.478.690[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.478.692[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.478.695[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.478.697[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.478.700[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.478.703[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.478.706[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.478.710[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.478.712[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.478.718[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.478.720[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.478.723[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.478.725[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.478.728[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.478.730[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.478.733[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.478.736[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.478.738[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.478.742[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.478.745[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.478.747[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.478.750[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.478.752[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.478.755[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.478.757[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.478.760[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.478.762[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.478.765[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.478.767[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.478.771[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.478.774[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.478.777[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.478.779[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.478.782[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.478.784[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.478.787[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.478.789[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.478.792[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.478.795[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.478.797[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.478.801[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.478.803[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.478.806[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.478.809[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.478.811[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.478.814[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.478.816[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.478.819[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.478.822[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.478.824[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.478.827[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.478.830[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.478.833[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.478.836[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.478.838[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.478.841[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.478.843[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.478.846[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.478.849[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.478.852[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.478.855[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.478.858[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.478.865[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.478.867[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.478.870[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.478.872[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.478.875[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.478.877[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.478.880[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.478.883[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.478.885[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.478.888[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.478.890[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.478.894[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.478.896[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.478.899[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.478.901[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.478.904[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.478.906[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.478.909[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.478.911[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.478.914[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.478.916[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.478.919[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.478.921[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.478.925[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.478.928[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.478.930[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.478.933[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.478.935[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.478.938[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.478.940[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.478.943[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.478.945[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.478.948[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.478.950[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.478.954[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.478.957[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.478.959[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.478.962[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.478.964[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.478.967[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.478.969[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.478.972[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.478.975[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.478.977[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.478.980[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.478.983[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.478.985[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.478.988[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.478.991[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.478.993[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.478.997[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.478.999[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.479.002[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.479.007[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.479.010[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.479.012[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.479.016[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.479.018[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.479.021[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.479.024[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.479.026[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.479.029[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.479.032[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.479.035[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.479.038[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.479.040[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.479.042[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.479.046[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.479.048[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.479.051[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.479.054[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.479.056[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.479.059[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.479.062[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.479.064[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.479.067[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.479.070[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.479.073[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.479.077[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.479.080[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.479.082[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.479.085[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.479.088[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.479.090[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.479.093[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.479.096[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.479.098[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.479.101[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.479.104[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.479.107[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.479.110[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.479.113[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.479.116[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.479.118[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.479.121[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.479.123[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.479.126[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.479.129[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.479.131[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.479.134[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.479.137[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.479.140[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.479.143[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.479.147[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.479.150[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.479.153[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.479.158[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.479.161[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.479.164[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.479.167[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.479.169[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.479.172[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.479.175[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.479.179[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.479.181[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.479.184[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.479.187[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.479.190[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.479.192[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.479.195[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.479.197[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.479.200[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.479.203[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.479.207[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.479.209[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.479.212[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.479.215[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.479.218[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.479.220[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.479.223[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.479.226[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.479.229[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.479.231[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.479.234[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.479.239[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.479.242[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.479.245[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.479.247[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.479.250[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.479.253[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.479.255[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.479.258[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.479.261[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.479.264[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.479.292[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.479.296[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.479.300[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.479.303[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.479.306[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.479.308[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.479.311[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.479.314[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.479.316[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.479.319[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.479.322[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.479.324[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.479.329[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.479.332[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.479.335[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.479.345[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.479.348[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.479.351[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.479.354[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.479.357[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.479.359[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.479.362[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.479.365[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.479.369[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.479.372[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.479.375[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.479.378[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.479.380[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.479.383[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.479.386[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.479.389[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.479.391[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.479.394[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.479.397[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.479.400[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.479.403[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.479.406[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.479.409[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.479.412[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.479.414[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.479.417[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.479.420[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.479.422[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.479.425[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.479.428[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.479.431[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.479.434[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.479.437[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.479.440[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.479.442[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.479.446[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.479.448[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.479.451[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.479.454[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.479.457[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.479.460[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.479.463[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.479.467[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.479.469[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.479.472[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.479.476[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.479.478[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.479.481[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.479.484[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.479.487[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.479.492[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.479.495[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.479.498[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.479.505[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.479.508[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.479.511[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.479.514[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.479.517[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.479.520[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.479.523[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.479.526[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.479.528[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.479.531[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.479.535[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.479.539[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.479.541[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.479.544[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.479.547[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.479.550[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.479.553[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.479.556[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.479.559[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.479.561[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.479.564[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.479.567[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.479.573[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.479.576[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.479.579[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.479.582[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.479.585[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.479.588[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.479.591[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.479.594[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.479.597[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.479.599[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.479.602[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.479.606[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.479.610[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.479.613[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.479.616[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.479.618[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.479.621[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.479.624[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.479.627[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.479.630[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.479.633[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.479.636[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.479.640[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.479.643[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.479.646[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.479.649[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.479.652[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.479.655[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.479.659[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.479.662[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.479.665[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.479.671[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.479.674[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.479.679[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.479.682[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.479.685[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.479.687[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.479.691[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.479.694[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.479.697[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.479.700[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.479.703[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.479.706[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.479.709[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.479.712[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.479.716[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.479.719[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.479.722[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.479.725[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.479.727[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.479.730[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.479.733[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.479.736[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.479.739[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.479.742[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.479.745[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.479.749[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.479.752[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.479.755[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.479.758[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.479.761[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.479.764[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.479.767[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.479.770[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.479.773[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.479.775[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.479.778[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.479.782[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.479.785[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.479.788[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.479.791[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.479.794[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.479.797[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.479.800[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.479.803[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.479.806[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.479.809[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.479.811[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.479.816[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.479.819[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.479.822[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.479.826[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.479.829[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.479.832[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.479.839[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.479.842[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.479.845[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.479.848[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.479.850[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.479.854[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.479.858[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.479.861[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.479.864[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.479.867[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.479.870[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.479.873[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.479.876[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.479.879[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.479.882[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.479.886[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.479.890[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.479.893[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.479.896[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.479.899[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.479.902[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.479.905[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.479.907[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.479.910[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.479.913[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.479.916[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.479.919[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.479.923[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.479.926[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.479.929[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.479.932[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.479.935[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.479.938[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.479.940[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.479.943[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.479.946[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.479.949[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.479.952[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.479.957[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.479.959[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.479.962[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.479.965[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.479.968[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.479.971[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.479.974[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.479.977[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.479.980[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.479.982[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.479.985[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.479.988[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.479.993[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.479.997[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.480.000[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.480.006[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.480.009[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.480.012[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.480.015[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.480.018[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.480.021[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.480.024[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.480.027[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.480.031[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.480.034[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.480.037[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.480.040[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.480.043[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.480.045[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.480.048[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.480.051[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.480.054[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.480.057[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.480.060[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.480.064[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.480.067[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.480.070[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.480.073[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.480.077[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.480.080[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.480.083[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.480.086[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.480.089[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.480.092[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.480.095[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.480.099[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.480.103[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.480.106[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.480.109[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.480.113[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.480.116[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.480.119[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.480.122[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.480.125[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.480.128[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.480.131[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.480.135[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.480.138[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.480.142[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.480.145[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.480.148[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.480.151[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.480.154[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.480.157[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.480.160[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.480.164[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.480.167[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.480.172[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.480.178[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.480.182[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.480.185[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.480.188[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.480.191[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.480.194[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.480.197[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.480.200[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.480.203[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.480.206[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.480.211[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.480.214[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.480.217[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.480.220[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.480.223[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.480.226[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.480.229[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.480.232[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.480.235[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.480.238[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.480.241[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.480.245[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.480.248[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.480.251[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.480.255[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.480.258[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.480.261[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.480.264[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.480.267[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.480.271[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.480.274[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.480.277[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.480.280[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.480.284[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.480.287[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.480.290[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.480.293[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.480.296[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.480.299[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.480.302[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.480.305[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.480.308[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.480.311[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.480.315[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.480.322[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.480.326[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.480.329[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.480.332[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.480.335[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.480.342[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.480.350[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.480.353[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.480.356[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.480.363[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.480.366[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.480.370[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.480.373[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.480.376[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.480.379[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.480.382[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.480.385[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.480.388[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.480.391[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.480.395[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.480.398[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.480.401[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.480.405[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.480.408[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.480.411[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.480.414[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.480.417[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.480.420[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.480.423[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.480.426[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.480.429[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.480.432[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.480.435[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.480.439[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.480.443[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.480.446[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.480.449[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.480.452[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.480.455[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.480.458[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.480.461[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.480.464[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.480.468[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.480.471[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.480.475[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.480.478[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.480.482[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.480.485[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.480.488[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.480.491[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.480.494[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.480.497[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.480.500[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.480.503[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.480.506[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.480.510[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.480.514[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.480.517[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.480.521[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.480.525[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.480.529[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.480.532[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.480.540[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.480.543[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.480.546[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.480.550[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.480.553[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.480.558[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.480.561[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.480.565[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.480.570[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.480.574[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.480.577[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.480.585[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.480.588[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.480.592[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.480.595[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.480.599[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.480.604[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.480.608[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.480.612[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.480.615[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.480.623[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.481.690[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.481.775[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.481.775[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.481.775[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.481.778[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.481.779[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.484.651[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.484.653[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.484.653[0m [32mI [0mllama_context: n_ctx         = 262144
[34m0.00.484.653[0m [32mI [0mllama_context: n_ctx_seq     = 262144
[34m0.00.484.653[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.484.653[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.484.654[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.484.654[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.484.654[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.484.656[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.484.656[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.484.656[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.00.484.660[0m [32mI [0mBuild with Macros:
[34m0.00.484.660[0m [32mI [0m  GGML_SYCL_FORCE_MMQ: no
[34m0.00.484.660[0m [32mI [0m  GGML_SYCL_F16: yes
[34m0.00.484.660[0m [32mI [0m  GGML_SYCL_GRAPH: yes
[34m0.00.484.660[0m [32mI [0m  GGML_SYCL_DNNL: yes
[34m0.00.484.660[0m [32mI [0m  GGML_SYCL_SUPPORT_LEVEL_ZERO: yes
[34m0.00.484.660[0m [32mI [0mRunning with Environment Variables:
[34m0.00.484.660[0m [32mI [0m  GGML_SYCL_DEBUG: 0
[34m0.00.484.660[0m [32mI [0m  GGML_SYCL_DISABLE_OPT: 0
[34m0.00.484.661[0m [32mI [0m  GGML_SYCL_DISABLE_GRAPH: 1
[34m0.00.484.661[0m [32mI [0m  GGML_SYCL_ENABLE_LEVEL_ZERO: 1
[34m0.00.484.661[0m [32mI [0m  GGML_SYCL_DISABLE_DNN: 0
[34m0.00.484.661[0m [32mI [0m  GGML_SYCL_PRIORITIZE_DMMV: 0
[34m0.00.484.661[0m [32mI [0m  GGML_SYCL_USE_ASYNC_MEM_OP: 1
[34m0.00.484.661[0m [32mI [0m  GGML_SYCL_ENABLE_FLASH_ATTN: 1
[34m0.00.484.663[0m [32mI [0mFound 1 SYCL devices:
[34m0.00.484.663[0m [32mI [0m|  |                   |                                       |       |Max    |        |Max  |Global |                     |
[34m0.00.484.663[0m [32mI [0m|  |                   |                                       |       |compute|Max work|sub  |mem    |                     |
[34m0.00.484.663[0m [32mI [0m|ID|        Device Type|                                   Name|Version|units  |group   |group|size   |       Driver version|
[34m0.00.484.663[0m [32mI [0m|--|-------------------|---------------------------------------|-------|-------|--------|-----|-------|---------------------|
[34m0.00.484.770[0m [32mI [0m| 0| [level_zero:gpu:0]|                Intel Graphics [0xe223]|   20.2|    256|    1024|   32| 34242M|         1.15.37833+4|
[34m0.00.484.771[0m [32mI [0mSYCL Optimization Feature:
[34m0.00.484.771[0m [32mI [0m|ID|        Device Type|Reorder|
[34m0.00.484.771[0m [32mI [0m|--|-------------------|-------|
[34m0.00.484.773[0m [32mI [0m| 0| [level_zero:gpu:0]|      Y|
[34m0.00.484.781[0m [33mD set_abort_callback: call
[0m[34m0.00.484.836[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.487.872[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.487.874[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.487.874[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.487.876[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.487.882[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.487.882[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.487.883[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.487.883[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.487.883[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.487.883[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.487.884[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.487.884[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.487.884[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.487.885[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.487.885[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.487.885[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.487.886[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.487.886[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.487.886[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.487.886[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.487.886[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.487.887[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.487.887[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.487.887[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.487.887[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.487.887[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.487.887[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.487.887[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.487.888[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.487.888[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.487.888[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.487.888[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.487.889[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.487.889[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.487.889[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.487.889[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.487.890[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.487.890[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.487.890[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.487.891[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.487.891[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.487.891[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.487.891[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.487.891[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.487.891[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.487.892[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.487.892[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.487.892[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.487.892[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.487.892[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.487.892[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.487.893[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.487.893[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.487.893[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.487.893[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.487.893[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.487.895[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.487.895[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.487.895[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.487.895[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.487.895[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.487.895[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.487.896[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.487.896[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.487.896[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.487.897[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.487.899[0m [32mI [0mllama_kv_cache: size = 16384.00 MiB (262144 cells,  16 layers,  1/1 seqs), K (f16): 8192.00 MiB, V (f16): 8192.00 MiB
[34m0.00.487.900[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.487.901[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.487.903[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.487.905[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.487.906[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.487.906[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.487.906[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.487.906[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.487.907[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.487.907[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.487.907[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.487.907[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.487.908[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.487.908[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.487.908[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.487.908[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.487.909[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.487.909[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.487.909[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.487.909[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.487.909[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.487.910[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.487.910[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.487.910[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.487.910[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.487.910[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.487.910[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.487.911[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.487.911[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.487.911[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.487.911[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.487.911[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.487.912[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.487.912[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.487.912[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.487.912[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.487.912[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.487.913[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.487.913[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.487.913[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.487.913[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.487.913[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.487.913[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.487.914[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.487.914[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.487.914[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.487.914[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.487.914[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.487.915[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.487.915[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.487.915[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.487.915[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.487.915[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.487.916[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.487.916[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.487.916[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.487.916[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.487.916[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.487.916[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.487.917[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.487.917[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.487.917[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.487.917[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.487.917[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.487.918[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.487.918[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.487.918[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.501.020[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   149.62 MiB
[34m0.00.501.025[0m [32mI [0mllama_memory_recurrent: size =  149.62 MiB (     1 cells,  65 layers,  1 seqs  0 rs_seq), R (f32):    5.62 MiB, S (f32):  144.00 MiB
[34m0.00.501.025[0m [33mD llama_context: enumerating backends
[0m[34m0.00.501.029[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.501.030[0m [32mI [0msched_reserve: reserving ...
[34m0.00.501.032[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.507.041[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.507.048[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.507.050[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.507.756[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.507.757[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.507.758[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.508.322[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.508.323[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.508.859[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.508.860[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.509.820[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.510.346[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.510.861[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   824.02 MiB
[34m0.00.510.862[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.00.510.863[0m [32mI [0msched_reserve: graph nodes  = 3704
[34m0.00.510.863[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.510.864[0m [32mI [0msched_reserve: reserve took 9.83 ms, sched copies = 1
[34m0.00.511.058[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.511.059[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 32358 + (33744 = 16386 +   16533 +     824) +      -33447 |
[34m0.00.511.059[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                   1214 =   682 +       0 +     532                |
[34m0.00.537.670[0m [32mI [0mcommon_params_fit_impl: projected to use 33744 MiB of device memory vs. 32358 MiB of free device memory
[34m0.00.537.673[0m [32mI [0mcommon_params_fit_impl: cannot meet free memory target of 1024 MiB, need to reduce device memory by 2410 MiB
[34m0.00.568.516[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.568.534[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.568.538[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.568.538[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.568.539[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.568.542[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.568.542[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.568.543[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.568.543[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.568.543[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.568.543[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.568.543[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.568.545[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.568.545[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.568.545[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.568.546[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.568.546[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.568.546[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.568.552[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.568.552[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.568.553[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.568.553[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.568.553[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.568.553[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.568.554[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.568.555[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.568.556[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.568.556[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.568.557[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.568.557[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.568.558[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.568.558[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.568.558[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.568.558[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.568.558[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.568.559[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.568.559[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.568.559[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.568.559[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.568.560[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.585.603[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.590.059[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.606.818[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.606.820[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.606.820[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.606.820[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.606.821[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.606.823[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.606.823[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.606.823[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.606.824[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.606.824[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.606.825[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.606.825[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.606.826[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.606.826[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.606.826[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.606.826[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.606.827[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.606.827[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.606.829[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.606.830[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.606.896[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32358 MiB free
[34m0.00.674.335[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.688.417[0m [32mI [0mload: 0 unused tokens
[34m0.00.688.426[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.688.427[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.688.427[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.688.427[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.688.427[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.688.428[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.688.428[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.688.428[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.688.428[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.688.429[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.688.662[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.689.981[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.690.055[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.690.237[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.692.588[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.692.962[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.696.528[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.701.413[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.702.723[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.703.734[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.704.486[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.705.497[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.714.805[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.714.807[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.714.807[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.714.808[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.714.808[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.714.808[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.715.230[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.764.222[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.764.230[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.764.230[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.764.231[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.764.231[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.764.231[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.764.231[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.764.231[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.764.234[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.764.235[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.764.235[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.764.235[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.764.236[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.764.236[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.764.236[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.764.237[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.764.238[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.764.238[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.764.239[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.764.240[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.764.240[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.764.240[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.764.240[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.764.240[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.764.240[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.764.241[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.764.241[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.764.241[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.764.241[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.764.242[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.764.242[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.764.242[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.764.242[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.764.242[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.764.243[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.764.243[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.764.243[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.764.243[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.764.244[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.764.244[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.764.244[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.764.244[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.764.245[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.764.245[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.764.245[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.764.245[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.764.245[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.764.246[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.764.246[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.764.247[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.764.247[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.764.247[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.764.247[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.764.247[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.764.247[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.764.247[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.764.247[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.764.248[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.764.248[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.764.248[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.764.248[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.764.248[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.764.248[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.764.248[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.764.248[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.764.249[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.764.249[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.764.249[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.764.249[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.764.249[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.764.302[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.302[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.302[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.302[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.302[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.303[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.303[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.303[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.303[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.303[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.303[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.303[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.303[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.303[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.304[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.304[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.304[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.304[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.304[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.304[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.304[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.304[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.304[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.305[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.306[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.306[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.306[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.306[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.306[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.306[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.306[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.306[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.306[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.307[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.307[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.307[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.307[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.307[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.307[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.307[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.307[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.308[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.309[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.309[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.309[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.309[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.309[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.309[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.764.380[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.764.386[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.764.389[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.764.392[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.764.396[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.764.399[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.764.402[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.764.406[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.764.409[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.764.411[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.764.414[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.764.417[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.764.432[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.764.435[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.764.438[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.764.441[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.764.443[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.764.446[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.764.450[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.764.452[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.764.455[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.764.458[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.764.461[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.764.464[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.764.467[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.764.469[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.764.472[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.764.478[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.764.481[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.764.483[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.764.486[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.764.489[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.764.492[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.764.494[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.764.510[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.764.513[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.764.515[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.764.518[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.764.520[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.764.523[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.764.526[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.764.528[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.764.531[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.764.533[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.764.536[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.764.539[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.764.542[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.764.547[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.764.549[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.764.552[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.764.557[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.764.560[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.764.562[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.764.565[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.764.567[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.764.570[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.764.573[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.764.577[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.764.579[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.764.582[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.764.585[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.764.588[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.764.590[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.764.593[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.764.595[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.764.598[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.764.600[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.764.603[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.764.608[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.764.612[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.764.614[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.764.617[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.764.619[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.764.622[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.764.638[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.764.640[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.764.643[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.764.645[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.764.648[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.764.651[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.764.654[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.764.656[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.764.659[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.764.661[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.764.664[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.764.667[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.764.669[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.764.672[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.764.674[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.764.677[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.764.680[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.764.682[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.764.685[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.764.688[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.764.690[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.764.695[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.764.698[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.764.700[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.764.702[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.764.705[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.764.708[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.764.725[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.764.727[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.764.733[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.764.735[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.764.738[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.764.740[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.764.743[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.764.745[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.764.748[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.764.750[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.764.753[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.764.756[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.764.759[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.764.762[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.764.764[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.764.767[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.764.769[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.764.772[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.764.774[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.764.778[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.764.782[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.764.785[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.764.788[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.764.791[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.764.793[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.764.796[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.764.798[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.764.800[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.764.803[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.764.805[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.764.808[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.764.810[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.764.812[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.764.815[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.764.819[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.764.822[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.764.824[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.764.827[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.764.830[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.764.833[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.764.836[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.764.838[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.764.841[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.764.843[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.764.846[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.764.849[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.764.852[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.764.854[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.764.857[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.764.860[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.764.862[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.764.866[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.764.870[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.764.872[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.764.875[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.764.880[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.764.884[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.764.886[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.764.889[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.764.891[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.764.894[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.764.896[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.764.899[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.764.902[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.764.904[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.764.907[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.764.909[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.764.913[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.764.915[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.764.918[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.764.920[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.764.935[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.764.938[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.764.940[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.764.943[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.764.946[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.764.948[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.764.951[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.764.954[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.764.957[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.764.961[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.764.964[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.764.966[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.764.969[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.764.971[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.764.974[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.764.977[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.764.979[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.764.982[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.764.985[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.764.988[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.764.991[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.764.993[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.764.996[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.764.998[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.765.001[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.765.003[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.765.006[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.765.009[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.765.011[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.765.015[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.765.017[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.765.021[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.765.023[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.765.026[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.765.030[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.765.032[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.765.035[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.765.040[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.765.043[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.765.045[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.765.048[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.765.051[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.765.053[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.765.056[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.765.058[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.765.061[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.765.063[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.765.066[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.765.068[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.765.071[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.765.073[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.765.076[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.765.079[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.765.081[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.765.084[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.765.086[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.765.089[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.765.091[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.765.094[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.765.096[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.765.099[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.765.101[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.765.104[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.765.107[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.765.110[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.765.112[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.765.115[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.765.117[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.765.119[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.765.122[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.765.124[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.765.127[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.765.129[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.765.132[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.765.135[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.765.138[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.765.140[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.765.143[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.765.145[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.765.148[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.765.150[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.765.153[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.765.156[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.765.158[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.765.160[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.765.164[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.765.166[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.765.170[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.765.172[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.765.175[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.765.180[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.765.182[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.765.185[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.765.187[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.765.190[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.765.192[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.765.196[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.765.198[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.765.201[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.765.203[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.765.206[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.765.209[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.765.211[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.765.213[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.765.216[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.765.218[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.765.221[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.765.224[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.765.227[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.765.229[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.765.232[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.765.234[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.765.237[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.765.239[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.765.242[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.765.244[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.765.247[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.765.249[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.765.253[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.765.255[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.765.258[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.765.260[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.765.262[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.765.265[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.765.267[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.765.270[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.765.272[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.765.274[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.765.277[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.765.279[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.765.283[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.765.285[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.765.288[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.765.290[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.765.292[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.765.295[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.765.297[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.765.300[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.765.302[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.765.305[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.765.308[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.765.311[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.765.314[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.765.319[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.765.322[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.765.324[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.765.327[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.765.329[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.765.331[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.765.334[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.765.340[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.765.344[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.765.347[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.765.350[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.765.352[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.765.355[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.765.357[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.765.359[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.765.362[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.765.364[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.765.367[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.765.369[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.765.371[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.765.375[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.765.377[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.765.380[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.765.382[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.765.385[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.765.387[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.765.390[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.765.392[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.765.395[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.765.397[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.765.399[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.765.403[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.765.405[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.765.408[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.765.410[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.765.413[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.765.415[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.765.418[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.765.420[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.765.423[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.765.425[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.765.428[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.765.431[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.765.433[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.765.436[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.765.438[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.765.441[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.765.443[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.765.446[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.765.448[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.765.452[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.765.454[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.765.457[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.765.463[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.765.466[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.765.468[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.765.471[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.765.473[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.765.475[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.765.478[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.765.481[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.765.483[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.765.486[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.765.489[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.765.492[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.765.494[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.765.497[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.765.499[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.765.502[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.765.504[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.765.507[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.765.509[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.765.512[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.765.514[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.765.517[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.765.520[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.765.523[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.765.527[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.765.529[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.765.532[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.765.534[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.765.537[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.765.540[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.765.542[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.765.545[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.765.547[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.765.550[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.765.554[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.765.556[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.765.559[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.765.562[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.765.564[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.765.567[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.765.569[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.765.572[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.765.574[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.765.577[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.765.580[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.765.583[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.765.586[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.765.588[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.765.591[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.765.594[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.765.597[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.765.600[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.765.602[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.765.608[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.765.611[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.765.613[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.765.617[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.765.619[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.765.622[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.765.625[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.765.627[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.765.630[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.765.633[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.765.635[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.765.638[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.765.640[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.765.643[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.765.646[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.765.649[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.765.652[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.765.654[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.765.657[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.765.659[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.765.662[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.765.665[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.765.667[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.765.670[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.765.673[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.765.676[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.765.679[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.765.681[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.765.684[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.765.686[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.765.689[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.765.691[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.765.694[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.765.696[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.765.699[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.765.702[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.765.705[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.765.708[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.765.711[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.765.714[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.765.716[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.765.719[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.765.721[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.765.724[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.765.726[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.765.729[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.765.731[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.765.735[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.765.738[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.765.741[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.765.745[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.765.747[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.765.750[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.765.756[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.765.758[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.765.761[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.765.764[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.765.766[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.765.769[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.765.774[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.765.777[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.765.779[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.765.782[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.765.785[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.765.787[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.765.790[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.765.792[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.765.795[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.765.798[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.765.800[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.765.804[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.765.806[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.765.809[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.765.811[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.765.814[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.765.817[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.765.819[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.765.822[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.765.825[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.765.827[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.765.830[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.765.833[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.765.836[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.765.839[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.765.841[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.765.844[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.765.846[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.765.849[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.765.852[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.765.855[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.765.857[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.765.860[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.765.864[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.765.867[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.765.870[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.765.872[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.765.875[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.765.878[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.765.880[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.765.883[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.765.886[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.765.888[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.765.891[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.765.896[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.765.899[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.765.902[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.765.908[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.765.910[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.765.913[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.765.916[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.765.919[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.765.921[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.765.924[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.765.927[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.765.931[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.765.934[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.765.937[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.765.940[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.765.943[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.765.945[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.765.948[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.765.951[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.765.954[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.765.956[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.765.959[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.765.963[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.765.966[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.765.968[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.765.972[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.765.974[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.765.977[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.765.980[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.765.983[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.765.985[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.765.988[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.765.991[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.765.994[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.765.997[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.766.000[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.766.003[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.766.006[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.766.008[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.766.011[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.766.014[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.766.017[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.766.020[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.766.022[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.766.025[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.766.029[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.766.031[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.766.034[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.766.037[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.766.040[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.766.042[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.766.045[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.766.048[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.766.052[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.766.055[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.766.058[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.766.065[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.766.068[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.766.071[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.766.074[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.766.076[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.766.079[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.766.082[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.766.085[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.766.087[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.766.090[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.766.093[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.766.097[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.766.100[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.766.102[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.766.105[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.766.108[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.766.111[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.766.114[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.766.117[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.766.119[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.766.122[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.766.125[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.766.128[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.766.131[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.766.134[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.766.137[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.766.140[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.766.143[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.766.145[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.766.148[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.766.151[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.766.154[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.766.156[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.766.160[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.766.163[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.766.166[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.766.168[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.766.171[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.766.174[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.766.177[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.766.180[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.766.182[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.766.185[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.766.188[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.766.192[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.766.194[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.766.197[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.766.199[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.766.202[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.766.205[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.766.209[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.766.212[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.766.214[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.766.220[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.766.223[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.766.227[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.766.229[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.766.232[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.766.235[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.766.237[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.766.240[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.766.243[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.766.246[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.766.249[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.766.251[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.766.254[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.766.257[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.766.260[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.766.263[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.766.266[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.766.269[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.766.271[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.766.274[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.766.277[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.766.280[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.766.283[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.766.338[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.766.341[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.766.345[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.766.348[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.766.351[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.766.354[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.766.357[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.766.360[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.766.363[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.766.366[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.766.369[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.766.371[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.766.374[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.766.379[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.766.382[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.766.385[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.766.388[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.766.391[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.766.394[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.766.397[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.766.400[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.766.402[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.766.405[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.766.408[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.766.412[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.766.415[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.766.418[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.766.422[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.766.425[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.766.427[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.766.434[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.766.436[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.766.439[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.766.442[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.766.445[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.766.448[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.766.451[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.766.454[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.766.457[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.766.460[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.766.463[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.766.465[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.766.468[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.766.471[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.766.474[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.766.477[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.766.481[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.766.483[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.766.486[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.766.489[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.766.492[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.766.495[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.766.498[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.766.501[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.766.504[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.766.507[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.766.510[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.766.514[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.766.516[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.766.519[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.766.522[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.766.525[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.766.528[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.766.531[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.766.534[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.766.537[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.766.540[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.766.543[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.766.547[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.766.550[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.766.553[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.766.556[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.766.559[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.766.562[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.766.564[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.766.567[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.766.570[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.766.573[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.766.576[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.766.579[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.766.584[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.766.587[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.766.590[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.766.596[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.766.599[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.766.602[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.766.605[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.766.608[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.766.611[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.766.614[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.766.617[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.766.621[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.766.624[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.766.627[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.766.630[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.766.633[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.766.636[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.766.639[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.766.642[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.766.645[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.766.648[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.766.651[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.766.654[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.766.657[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.766.660[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.766.663[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.766.666[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.766.669[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.766.672[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.766.675[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.766.678[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.766.681[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.766.684[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.766.687[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.766.690[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.766.693[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.766.696[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.766.699[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.766.702[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.766.705[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.766.708[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.766.711[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.766.714[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.766.717[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.766.721[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.766.723[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.766.726[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.766.729[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.766.732[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.766.735[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.766.738[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.766.741[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.766.744[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.766.748[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.766.751[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.766.755[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.766.762[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.766.765[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.766.768[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.766.771[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.766.774[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.766.777[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.766.780[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.766.783[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.766.786[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.766.789[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.766.793[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.766.796[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.766.799[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.766.802[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.766.805[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.766.808[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.766.811[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.766.814[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.766.816[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.766.819[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.766.822[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.766.825[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.766.829[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.766.832[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.766.835[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.766.839[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.766.842[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.766.845[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.766.848[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.766.851[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.766.854[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.766.857[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.766.860[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.766.864[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.766.867[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.766.870[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.766.873[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.766.876[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.766.880[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.766.883[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.766.886[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.766.889[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.766.892[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.766.895[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.766.899[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.766.902[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.766.905[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.766.908[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.766.911[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.766.915[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.766.920[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.766.923[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.766.926[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.766.933[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.766.936[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.766.941[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.766.944[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.766.947[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.766.950[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.766.954[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.766.958[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.766.963[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.766.966[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.766.970[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.766.977[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.766.981[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.766.985[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.766.988[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.766.992[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.766.995[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.766.999[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.767.002[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.767.006[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.767.013[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.768.063[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.768.143[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.768.143[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.768.143[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.768.144[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.768.145[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.770.896[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.770.898[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.770.898[0m [32mI [0mllama_context: n_ctx         = 4096
[34m0.00.770.898[0m [32mI [0mllama_context: n_ctx_seq     = 4096
[34m0.00.770.898[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.770.898[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.770.899[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.770.899[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.770.899[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.770.900[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.770.901[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.770.901[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.00.770.901[0m [35mW llama_context: n_ctx_seq (4096) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.00.770.907[0m [33mD set_abort_callback: call
[0m[34m0.00.770.958[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.770.978[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.770.978[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.770.978[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.770.979[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.770.982[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.770.983[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.770.983[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.770.983[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.770.984[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.770.984[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.770.984[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.770.984[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.770.985[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.770.985[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.770.985[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.770.985[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.770.986[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.770.986[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.770.986[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.770.987[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.770.987[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.770.987[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.770.987[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.770.987[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.770.988[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.770.988[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.770.988[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.770.988[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.770.988[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.770.988[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.770.989[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.770.989[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.770.989[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.770.989[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.770.989[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.770.989[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.770.990[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.770.990[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.770.991[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.770.991[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.770.991[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.770.991[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.770.991[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.770.991[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.770.992[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.770.992[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.770.992[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.770.992[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.770.992[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.770.992[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.770.993[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.770.993[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.770.993[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.770.993[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.770.993[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.770.993[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.770.994[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.770.994[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.770.995[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.770.995[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.770.995[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.770.995[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.770.995[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.770.995[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.770.996[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.770.996[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.770.998[0m [32mI [0mllama_kv_cache: size =  256.00 MiB (  4096 cells,  16 layers,  1/1 seqs), K (f16):  128.00 MiB, V (f16):  128.00 MiB
[34m0.00.770.999[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.770.999[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.771.000[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.771.001[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.771.001[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.771.002[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.771.002[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.771.002[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.771.002[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.771.003[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.771.003[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.771.003[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.771.003[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.771.003[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.771.003[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.771.004[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.771.004[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.771.004[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.771.004[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.771.004[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.771.005[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.771.005[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.771.005[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.771.006[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.771.006[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.771.006[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.771.006[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.771.006[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.771.007[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.771.007[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.771.007[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.771.007[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.771.007[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.771.008[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.771.008[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.771.008[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.771.008[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.771.008[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.771.008[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.771.009[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.771.009[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.771.010[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.771.010[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.771.010[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.771.010[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.771.010[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.771.011[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.771.011[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.771.011[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.771.011[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.771.011[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.771.012[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.771.012[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.771.012[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.771.012[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.771.012[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.771.013[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.771.013[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.771.013[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.771.013[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.771.014[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.771.014[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.771.014[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.771.014[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.771.014[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.771.015[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.771.015[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.772.087[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   149.62 MiB
[34m0.00.772.090[0m [32mI [0mllama_memory_recurrent: size =  149.62 MiB (     1 cells,  65 layers,  1 seqs  0 rs_seq), R (f32):    5.62 MiB, S (f32):  144.00 MiB
[34m0.00.772.090[0m [33mD llama_context: enumerating backends
[0m[34m0.00.772.091[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.772.092[0m [32mI [0msched_reserve: reserving ...
[34m0.00.772.092[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.778.773[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.778.776[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.778.777[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.779.417[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.779.418[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.779.419[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.779.948[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.779.949[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.780.484[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.780.485[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.781.618[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.782.135[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.782.656[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   513.02 MiB
[34m0.00.782.657[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =    28.02 MiB
[34m0.00.782.657[0m [32mI [0msched_reserve: graph nodes  = 3704
[34m0.00.782.657[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.782.658[0m [32mI [0msched_reserve: reserve took 10.56 ms, sched copies = 1
[34m0.00.782.817[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.782.818[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 32358 + (17305 = 16386 +     405 +     513) +      -17008 |
[34m0.00.782.818[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                    710 =   682 +       0 +      28                |
[34m0.00.809.284[0m [32mI [0mcommon_params_fit_impl: context size reduced from 262144 to 224256 -> need 2413 MiB less memory in total
[34m0.00.809.286[0m [32mI [0mcommon_params_fit_impl: entire model can be fit by reducing context
[34m0.00.809.287[0m [32mI [0mcommon_fit_params: successfully fit params to free device memory
[34m0.00.809.289[0m [32mI [0mcommon_fit_params: fitting params to free memory took 0.58 seconds
[34m0.00.840.135[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.840.152[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.840.156[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.840.156[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.840.157[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.840.159[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.840.159[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.840.159[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.840.160[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.840.160[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.840.160[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.840.160[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.840.161[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.840.162[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.840.162[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.840.162[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.840.162[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.840.163[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.840.168[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.840.168[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.840.169[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.840.169[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.840.170[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.840.170[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.840.170[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.840.171[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.840.172[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.840.173[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.840.173[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.840.174[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.840.174[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.840.174[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.840.174[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.840.175[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.840.175[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.840.175[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.840.176[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.840.176[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.840.176[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.840.176[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.857.223[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.861.765[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.878.525[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.878.527[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.878.527[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.878.528[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.878.528[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.878.530[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.878.531[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.878.531[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.878.532[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.878.532[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.878.533[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.878.533[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.878.534[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.878.534[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.878.534[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.878.534[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.878.535[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.878.535[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.878.536[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.878.538[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.878.600[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32358 MiB free
[34m0.00.943.382[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.957.725[0m [32mI [0mload: 0 unused tokens
[34m0.00.957.734[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.957.734[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.957.735[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.957.735[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.957.735[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.957.735[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.957.736[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.957.736[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.957.736[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.957.736[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.957.969[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.959.257[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.959.330[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.959.520[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.961.874[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.962.247[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.965.871[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.970.791[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.972.120[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.973.136[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.973.935[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.974.934[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.984.310[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.984.312[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.984.312[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.984.313[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.984.313[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.984.313[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.984.739[0m [32mI [0mload: special tokens cache size = 33
[34m0.01.032.400[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.01.032.408[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.01.032.408[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.01.032.408[0m [32mI [0mprint_info: no_alloc              = 0
[34m0.01.032.409[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.01.032.409[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.01.032.409[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.01.032.409[0m [32mI [0mprint_info: n_layer               = 65
[34m0.01.032.412[0m [32mI [0mprint_info: n_head                = 24
[34m0.01.032.413[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.01.032.413[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.01.032.413[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.01.032.413[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.01.032.414[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.01.032.414[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.01.032.415[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.01.032.415[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.01.032.416[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.01.032.417[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.01.032.417[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.01.032.418[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.01.032.418[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.01.032.418[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.01.032.418[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.01.032.418[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.01.032.419[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.01.032.419[0m [32mI [0mprint_info: n_expert              = 0
[34m0.01.032.419[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.01.032.419[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.01.032.419[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.01.032.419[0m [32mI [0mprint_info: causal attn           = 1
[34m0.01.032.420[0m [32mI [0mprint_info: pooling type          = -1
[34m0.01.032.420[0m [32mI [0mprint_info: rope type             = 40
[34m0.01.032.420[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.01.032.421[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.01.032.421[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.01.032.421[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.01.032.422[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.01.032.422[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.01.032.422[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.01.032.422[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.01.032.423[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.01.032.423[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.01.032.423[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.01.032.423[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.01.032.423[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.01.032.423[0m [32mI [0mprint_info: model type            = 27B
[34m0.01.032.424[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.01.032.424[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.01.032.424[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.01.032.424[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.01.032.425[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.01.032.425[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.01.032.425[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.01.032.425[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.01.032.425[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.01.032.425[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.01.032.425[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.01.032.425[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.01.032.426[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.01.032.426[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.01.032.426[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.01.032.426[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.01.032.426[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.01.032.426[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.01.032.426[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.01.032.426[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.01.032.426[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.01.032.427[0m [32mI [0mprint_info: max token length      = 256
[34m0.01.032.427[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = true, direct_io = false)
[34m0.01.032.477[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.477[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.478[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.478[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.478[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.478[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.478[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.478[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.478[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.478[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.478[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.479[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.479[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.479[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.479[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.479[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.479[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.479[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.490[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.490[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.491[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.491[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.491[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.491[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.491[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.491[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.491[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.491[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.492[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.493[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.494[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.494[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.494[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.494[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.494[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.494[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.494[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.494[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.494[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.495[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.495[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.495[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.495[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.495[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.495[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.495[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.495[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.496[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.032.530[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.01.032.535[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.01.032.538[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.01.032.541[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.01.032.544[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.01.032.548[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.01.032.550[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.01.032.554[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.01.032.557[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.01.032.560[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.01.032.563[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.01.032.565[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.01.032.568[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.01.032.571[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.01.032.574[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.01.032.577[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.01.032.579[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.01.032.582[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.01.032.585[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.01.032.588[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.01.032.590[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.01.032.593[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.01.032.596[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.01.032.598[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.01.032.602[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.01.032.605[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.01.032.608[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.01.032.615[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.01.032.618[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.01.032.621[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.01.032.624[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.01.032.627[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.01.032.630[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.01.032.633[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.01.032.636[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.01.032.638[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.01.032.641[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.01.032.644[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.01.032.647[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.01.032.649[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.01.032.652[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.01.032.654[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.01.032.657[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.01.032.659[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.01.032.662[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.01.032.665[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.01.032.668[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.01.032.672[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.01.032.675[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.01.032.677[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.01.032.683[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.01.032.686[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.01.032.689[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.01.032.692[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.01.032.696[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.01.032.700[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.01.032.702[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.01.032.705[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.01.032.708[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.01.032.710[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.01.032.727[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.01.032.729[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.01.032.732[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.01.032.734[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.01.032.737[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.01.032.740[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.01.032.742[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.01.032.745[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.01.032.747[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.01.032.750[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.01.032.753[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.01.032.755[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.01.032.758[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.01.032.761[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.01.032.764[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.01.032.766[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.01.032.769[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.01.032.772[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.01.032.774[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.01.032.777[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.01.032.779[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.01.032.782[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.01.032.785[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.01.032.787[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.01.032.790[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.01.032.793[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.01.032.796[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.01.032.798[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.01.032.801[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.01.032.804[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.01.032.806[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.01.032.809[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.01.032.811[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.01.032.814[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.01.032.817[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.01.032.819[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.01.032.822[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.01.032.824[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.01.032.827[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.01.032.830[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.01.032.834[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.01.032.836[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.01.032.839[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.01.032.845[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.01.032.847[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.01.032.850[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.01.032.853[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.01.032.855[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.01.032.858[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.01.032.861[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.01.032.864[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.01.032.867[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.01.032.869[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.01.032.872[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.01.032.874[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.01.032.877[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.01.032.879[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.01.032.882[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.01.032.884[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.01.032.887[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.01.032.889[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.01.032.892[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.01.032.894[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.01.032.897[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.01.032.900[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.01.032.902[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.01.032.905[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.01.032.908[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.01.032.910[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.01.032.913[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.01.032.915[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.01.032.918[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.01.032.920[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.01.032.923[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.01.032.926[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.01.032.928[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.01.032.930[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.01.032.933[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.01.032.936[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.01.032.939[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.01.032.942[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.01.032.945[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.01.032.948[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.01.032.950[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.01.032.953[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.01.032.955[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.01.032.958[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.01.032.960[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.01.032.963[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.01.032.965[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.01.032.968[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.01.032.971[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.01.032.974[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.01.032.977[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.01.032.980[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.01.032.983[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.01.032.988[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.01.032.991[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.01.032.994[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.01.032.997[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.01.032.999[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.01.033.002[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.01.033.004[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.01.033.007[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.01.033.010[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.01.033.013[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.01.033.016[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.01.033.018[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.01.033.021[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.01.033.024[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.01.033.026[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.01.033.029[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.01.033.031[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.01.033.034[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.01.033.036[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.01.033.039[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.01.033.042[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.01.033.044[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.01.033.047[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.01.033.050[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.01.033.052[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.01.033.055[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.01.033.057[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.01.033.060[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.01.033.063[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.01.033.065[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.01.033.068[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.01.033.070[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.01.033.073[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.01.033.075[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.01.033.078[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.01.033.081[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.01.033.083[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.01.033.086[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.01.033.089[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.01.033.092[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.01.033.094[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.01.033.097[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.01.033.099[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.01.033.102[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.01.033.104[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.01.033.107[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.01.033.109[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.01.033.112[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.01.033.115[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.01.033.117[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.01.033.121[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.01.033.124[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.01.033.126[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.01.033.132[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.01.033.135[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.01.033.137[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.01.033.140[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.01.033.142[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.01.033.145[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.01.033.148[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.01.033.150[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.01.033.153[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.01.033.156[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.01.033.158[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.01.033.161[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.01.033.164[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.01.033.167[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.01.033.169[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.01.033.172[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.01.033.174[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.01.033.177[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.01.033.179[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.01.033.182[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.01.033.185[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.01.033.188[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.01.033.191[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.01.033.193[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.01.033.196[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.01.033.199[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.01.033.201[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.01.033.204[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.01.033.206[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.01.033.209[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.01.033.211[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.01.033.214[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.01.033.216[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.01.033.219[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.01.033.222[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.01.033.224[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.01.033.227[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.01.033.230[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.01.033.232[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.01.033.235[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.01.033.237[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.01.033.240[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.01.033.242[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.01.033.245[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.01.033.248[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.01.033.250[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.01.033.253[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.01.033.256[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.01.033.258[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.01.033.261[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.01.033.265[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.01.033.267[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.01.033.270[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.01.033.275[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.01.033.278[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.01.033.281[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.01.033.283[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.01.033.286[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.01.033.288[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.01.033.291[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.01.033.293[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.01.033.296[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.01.033.298[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.01.033.301[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.01.033.304[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.01.033.306[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.01.033.309[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.01.033.311[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.01.033.314[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.01.033.317[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.01.033.319[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.01.033.322[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.01.033.325[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.01.033.327[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.01.033.330[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.01.033.333[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.01.033.335[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.01.033.345[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.01.033.349[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.01.033.353[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.01.033.357[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.01.033.360[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.01.033.363[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.01.033.365[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.01.033.368[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.01.033.370[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.01.033.373[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.01.033.376[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.01.033.379[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.01.033.382[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.01.033.384[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.01.033.387[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.01.033.389[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.01.033.392[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.01.033.395[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.01.033.397[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.01.033.400[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.01.033.402[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.01.033.405[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.01.033.407[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.01.033.410[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.01.033.412[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.01.033.415[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.01.033.419[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.01.033.422[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.01.033.425[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.01.033.430[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.01.033.433[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.01.033.435[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.01.033.438[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.01.033.440[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.01.033.443[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.01.033.446[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.01.033.449[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.01.033.451[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.01.033.454[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.01.033.456[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.01.033.459[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.01.033.461[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.01.033.464[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.01.033.466[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.01.033.469[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.01.033.472[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.01.033.474[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.01.033.477[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.01.033.479[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.01.033.482[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.01.033.485[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.01.033.487[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.01.033.490[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.01.033.493[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.01.033.495[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.01.033.498[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.01.033.500[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.01.033.503[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.01.033.505[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.01.033.508[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.01.033.510[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.01.033.513[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.01.033.516[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.01.033.518[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.01.033.521[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.01.033.524[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.01.033.526[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.01.033.529[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.01.033.532[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.01.033.534[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.01.033.537[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.01.033.539[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.01.033.542[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.01.033.545[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.01.033.547[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.01.033.550[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.01.033.552[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.01.033.555[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.01.033.558[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.01.033.561[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.01.033.564[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.01.033.567[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.01.033.572[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.01.033.575[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.01.033.578[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.01.033.580[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.01.033.583[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.01.033.586[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.01.033.588[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.01.033.591[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.01.033.594[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.01.033.596[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.01.033.600[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.01.033.603[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.01.033.605[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.01.033.608[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.01.033.610[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.01.033.613[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.01.033.616[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.01.033.636[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.01.033.638[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.01.033.641[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.01.033.644[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.01.033.647[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.01.033.649[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.01.033.652[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.01.033.655[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.01.033.658[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.01.033.661[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.01.033.663[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.01.033.666[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.01.033.669[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.01.033.672[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.01.033.675[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.01.033.677[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.01.033.680[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.01.033.683[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.01.033.685[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.01.033.688[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.01.033.691[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.01.033.694[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.01.033.696[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.01.033.699[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.01.033.702[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.01.033.704[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.01.033.707[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.01.033.710[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.01.033.712[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.01.033.715[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.01.033.718[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.01.033.720[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.01.033.723[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.01.033.727[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.01.033.730[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.01.033.732[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.01.033.738[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.01.033.741[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.01.033.744[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.01.033.747[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.01.033.749[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.01.033.752[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.01.033.755[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.01.033.758[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.01.033.761[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.01.033.763[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.01.033.766[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.01.033.769[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.01.033.772[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.01.033.774[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.01.033.777[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.01.033.780[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.01.033.782[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.01.033.785[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.01.033.787[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.01.033.790[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.01.033.793[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.01.033.798[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.01.033.800[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.01.033.803[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.01.033.806[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.01.033.809[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.01.033.811[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.01.033.814[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.01.033.817[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.01.033.819[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.01.033.822[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.01.033.825[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.01.033.827[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.01.033.830[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.01.033.833[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.01.033.836[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.01.033.838[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.01.033.841[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.01.033.844[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.01.033.847[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.01.033.849[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.01.033.852[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.01.033.855[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.01.033.857[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.01.033.860[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.01.033.863[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.01.033.865[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.01.033.868[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.01.033.871[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.01.033.874[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.01.033.877[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.01.033.880[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.01.033.883[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.01.033.889[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.01.033.892[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.01.033.894[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.01.033.897[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.01.033.900[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.01.033.902[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.01.033.905[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.01.033.908[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.01.033.911[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.01.033.914[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.01.033.916[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.01.033.919[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.01.033.922[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.01.033.924[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.01.033.927[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.01.033.930[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.01.033.933[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.01.033.935[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.01.033.938[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.01.033.941[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.01.033.943[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.01.033.946[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.01.033.949[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.01.033.952[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.01.033.954[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.01.033.957[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.01.033.960[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.01.033.962[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.01.033.965[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.01.033.968[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.01.033.970[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.01.033.973[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.01.033.976[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.01.033.978[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.01.033.981[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.01.033.985[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.01.033.987[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.01.033.990[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.01.033.993[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.01.033.996[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.01.033.999[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.01.034.001[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.01.034.004[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.01.034.007[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.01.034.010[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.01.034.013[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.01.034.015[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.01.034.018[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.01.034.021[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.01.034.024[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.01.034.028[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.01.034.031[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.01.034.034[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.01.034.040[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.01.034.043[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.01.034.046[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.01.034.049[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.01.034.052[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.01.034.054[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.01.034.057[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.01.034.060[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.01.034.063[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.01.034.066[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.01.034.069[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.01.034.072[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.01.034.075[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.01.034.077[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.01.034.080[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.01.034.083[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.01.034.086[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.01.034.089[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.01.034.091[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.01.034.094[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.01.034.097[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.01.034.100[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.01.034.103[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.01.034.106[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.01.034.109[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.01.034.112[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.01.034.115[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.01.034.118[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.01.034.121[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.01.034.124[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.01.034.127[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.01.034.130[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.01.034.133[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.01.034.135[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.01.034.138[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.01.034.141[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.01.034.144[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.01.034.147[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.01.034.150[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.01.034.153[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.01.034.155[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.01.034.158[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.01.034.161[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.01.034.164[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.01.034.167[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.01.034.170[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.01.034.172[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.01.034.175[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.01.034.178[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.01.034.181[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.01.034.185[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.01.034.188[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.01.034.191[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.01.034.197[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.01.034.200[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.01.034.203[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.01.034.206[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.01.034.209[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.01.034.212[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.01.034.215[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.01.034.218[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.01.034.221[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.01.034.224[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.01.034.227[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.01.034.230[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.01.034.232[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.01.034.235[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.01.034.238[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.01.034.241[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.01.034.244[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.01.034.247[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.01.034.249[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.01.034.252[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.01.034.255[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.01.034.258[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.01.034.261[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.01.034.264[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.01.034.267[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.01.034.270[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.01.034.272[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.01.034.275[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.01.034.278[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.01.034.281[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.01.034.284[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.01.034.287[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.01.034.290[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.01.034.292[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.01.034.295[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.01.034.298[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.01.034.301[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.01.034.304[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.01.034.307[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.01.034.310[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.01.034.313[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.01.034.315[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.01.034.318[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.01.034.321[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.01.034.324[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.01.034.327[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.01.034.330[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.01.034.332[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.01.034.335[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.01.034.342[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.01.034.346[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.01.034.349[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.01.034.352[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.01.034.359[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.01.034.362[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.01.034.365[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.01.034.367[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.01.034.370[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.01.034.373[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.01.034.376[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.01.034.379[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.01.034.382[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.01.034.385[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.01.034.388[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.01.034.391[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.01.034.393[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.01.034.396[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.01.034.399[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.01.034.402[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.01.034.405[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.01.034.408[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.01.034.411[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.01.034.413[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.01.034.416[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.01.034.419[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.01.034.422[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.01.034.425[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.01.034.428[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.01.034.431[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.01.034.434[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.01.034.437[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.01.034.440[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.01.034.443[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.01.034.445[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.01.034.449[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.01.034.451[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.01.034.454[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.01.034.457[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.01.034.460[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.01.034.463[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.01.034.466[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.01.034.469[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.01.034.472[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.01.034.475[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.01.034.478[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.01.034.481[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.01.034.484[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.01.034.487[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.01.034.490[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.01.034.492[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.01.034.495[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.01.034.498[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.01.034.502[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.01.034.506[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.01.034.509[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.01.034.512[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.01.034.518[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.01.034.521[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.01.034.524[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.01.034.527[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.01.034.530[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.01.034.533[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.01.034.536[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.01.034.539[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.01.034.542[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.01.034.544[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.01.034.547[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.01.034.550[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.01.034.553[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.01.034.556[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.01.034.559[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.01.034.562[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.01.034.565[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.01.034.568[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.01.034.571[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.01.034.574[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.01.034.577[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.01.034.580[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.01.034.583[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.01.034.586[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.01.034.589[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.01.034.593[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.01.034.595[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.01.034.598[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.01.034.601[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.01.034.604[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.01.034.608[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.01.034.611[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.01.034.613[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.01.034.616[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.01.034.620[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.01.034.623[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.01.034.626[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.01.034.629[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.01.034.632[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.01.034.635[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.01.034.638[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.01.034.641[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.01.034.644[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.01.034.647[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.01.034.650[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.01.034.653[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.01.034.656[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.01.034.659[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.01.034.663[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.01.034.666[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.01.034.671[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.01.034.674[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.01.034.677[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.01.034.684[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.01.034.687[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.01.034.690[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.01.034.693[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.01.034.696[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.01.034.699[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.01.034.702[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.01.034.705[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.01.034.708[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.01.034.712[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.01.034.715[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.01.034.718[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.01.034.721[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.01.034.724[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.01.034.727[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.01.034.730[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.01.034.733[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.01.034.736[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.01.034.739[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.01.034.742[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.01.034.745[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.01.034.748[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.01.034.751[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.01.034.755[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.01.034.758[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.01.034.761[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.01.034.764[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.01.034.767[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.01.034.770[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.01.034.773[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.01.034.776[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.01.034.779[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.01.034.782[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.01.034.785[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.01.034.788[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.01.034.792[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.01.034.795[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.01.034.798[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.01.034.801[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.01.034.805[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.01.034.808[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.01.034.810[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.01.034.813[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.01.034.817[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.01.034.820[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.01.034.823[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.01.034.826[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.01.034.829[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.01.034.832[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.01.034.835[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.01.034.839[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.01.034.842[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.01.034.845[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.01.034.852[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.01.034.855[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.01.034.858[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.01.034.861[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.01.034.864[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.01.034.867[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.01.034.870[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.01.034.873[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.01.034.876[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.01.034.879[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.01.034.882[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.01.034.885[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.01.034.888[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.01.034.891[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.01.034.894[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.01.034.897[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.01.034.900[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.01.034.903[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.01.034.906[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.01.034.909[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.01.034.912[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.01.034.916[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.01.034.919[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.01.034.922[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.01.034.925[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.01.034.928[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.01.034.931[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.01.034.934[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.01.034.937[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.01.034.941[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.01.034.944[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.01.034.947[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.01.034.950[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.01.034.953[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.01.034.956[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.01.034.959[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.01.034.963[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.01.034.966[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.01.034.969[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.01.034.972[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.01.034.975[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.01.034.979[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.01.034.982[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.01.034.985[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.01.034.988[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.01.034.991[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.01.034.994[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.01.034.997[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.01.035.001[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.01.035.005[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.01.035.010[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.01.035.013[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.01.035.016[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.01.035.024[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.01.035.027[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.01.035.030[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.01.035.034[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.01.035.037[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.01.035.040[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.01.035.044[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.01.035.048[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.01.035.053[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.01.035.056[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.01.035.060[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.01.035.067[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.01.035.071[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.01.035.075[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.01.035.078[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.01.035.081[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.01.035.085[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.01.035.089[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.01.035.093[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.01.035.096[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.01.035.103[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.01.036.170[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.04.724.247[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.04.724.250[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.04.724.250[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.04.724.253[0m [32mI [0mload_tensors:   CPU_Mapped model buffer size =   682.03 MiB
[34m0.04.724.254[0m [32mI [0mload_tensors:        SYCL0 model buffer size = 16386.94 MiB
.............................................................................................
[34m0.11.028.257[0m [32mI [0mcommon_init_result: added <|endoftext|> logit bias = -inf
[34m0.11.028.258[0m [32mI [0mcommon_init_result: added <|im_end|> logit bias = -inf
[34m0.11.028.258[0m [32mI [0mcommon_init_result: added <|fim_pad|> logit bias = -inf
[34m0.11.028.258[0m [32mI [0mcommon_init_result: added <|repo_name|> logit bias = -inf
[34m0.11.028.259[0m [32mI [0mcommon_init_result: added <|file_sep|> logit bias = -inf
[34m0.11.028.305[0m [32mI [0mllama_context: constructing llama_context
[34m0.11.028.306[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.11.028.306[0m [32mI [0mllama_context: n_ctx         = 224256
[34m0.11.028.307[0m [32mI [0mllama_context: n_ctx_seq     = 224256
[34m0.11.028.307[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.11.028.307[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.11.028.307[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.11.028.307[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.11.028.308[0m [32mI [0mllama_context: kv_unified    = false
[34m0.11.028.309[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.11.028.310[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.11.028.310[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.11.028.310[0m [35mW llama_context: n_ctx_seq (224256) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.11.028.318[0m [33mD set_abort_callback: call
[0m[34m0.11.028.374[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.11.029.557[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.11.029.558[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.11.029.558[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.11.029.560[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.11.029.564[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.11.029.564[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.11.029.564[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.11.029.565[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.11.029.565[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.11.029.565[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.11.029.566[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.11.029.566[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.11.029.568[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.11.029.568[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.11.029.568[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.11.029.568[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.11.029.569[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.11.029.569[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.11.029.569[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.11.029.569[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.11.029.570[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.11.029.570[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.11.029.570[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.11.029.570[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.11.029.570[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.11.029.570[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.11.029.570[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.11.029.570[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.11.029.571[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.11.029.571[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.11.029.571[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.11.029.571[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.11.029.573[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.11.029.573[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.11.029.573[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.11.029.573[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.11.029.573[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.11.029.574[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.11.029.574[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.11.029.574[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.11.029.574[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.11.029.574[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.11.029.574[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.11.029.574[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.11.029.575[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.11.029.575[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.11.029.575[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.11.029.575[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.11.029.575[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.11.029.575[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.11.029.575[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.11.029.576[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.11.029.577[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.11.029.577[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.11.029.577[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.11.029.577[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.11.029.579[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.11.029.579[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.11.029.579[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.11.029.579[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.11.029.579[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.11.029.579[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.11.029.579[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.11.029.580[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.11.029.580[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.11.032.517[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size = 14016.00 MiB
[34m0.11.132.119[0m [32mI [0mllama_kv_cache: size = 14016.00 MiB (224256 cells,  16 layers,  1/1 seqs), K (f16): 7008.00 MiB, V (f16): 7008.00 MiB
[34m0.11.132.121[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.11.132.121[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.11.132.125[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.11.132.127[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.11.132.127[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.11.132.128[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.11.132.128[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.11.132.128[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.11.132.128[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.11.132.129[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.11.132.129[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.11.132.129[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.11.132.130[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.11.132.130[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.11.132.130[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.11.132.130[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.11.132.130[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.11.132.131[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.11.132.131[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.11.132.131[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.11.132.131[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.11.132.131[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.11.132.131[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.11.132.132[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.11.132.132[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.11.132.132[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.11.132.132[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.11.132.132[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.11.132.133[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.11.132.133[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.11.132.133[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.11.132.133[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.11.132.133[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.11.132.133[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.11.132.134[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.11.132.134[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.11.132.134[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.11.132.134[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.11.132.134[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.11.132.135[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.11.132.135[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.11.132.135[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.11.132.135[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.11.132.135[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.11.132.136[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.11.132.136[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.11.132.136[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.11.132.136[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.11.132.136[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.11.132.137[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.11.132.137[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.11.132.137[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.11.132.137[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.11.132.137[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.11.132.137[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.11.132.138[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.11.132.138[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.11.132.138[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.11.132.138[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.11.132.138[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.11.132.138[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.11.132.139[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.11.132.139[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.11.132.139[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.11.132.139[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.11.132.139[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.11.132.139[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.11.133.446[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   149.62 MiB
[34m0.11.133.450[0m [32mI [0mllama_memory_recurrent: size =  149.62 MiB (     1 cells,  65 layers,  1 seqs  0 rs_seq), R (f32):    5.62 MiB, S (f32):  144.00 MiB
[34m0.11.133.451[0m [33mD llama_context: enumerating backends
[0m[34m0.11.133.454[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.11.133.455[0m [32mI [0msched_reserve: reserving ...
[34m0.11.133.456[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.11.135.691[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.11.135.695[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.11.135.696[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.11.136.356[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.11.136.357[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.11.136.358[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.11.136.889[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.11.136.890[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.11.137.441[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.11.137.442[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.11.138.529[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.11.139.340[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.11.140.135[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   713.02 MiB
[34m0.11.140.137[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   458.02 MiB
[34m0.11.140.137[0m [32mI [0msched_reserve: graph nodes  = 3704
[34m0.11.140.137[0m [32mI [0msched_reserve: graph splits = 2
[34m0.11.140.138[0m [32mI [0msched_reserve: reserve took 6.68 ms, sched copies = 1
[34m0.11.140.243[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.11.140.244[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.11.140.244[0m [32mI [0mcommon_init_from_params: warming up the model with an empty run - please wait ... (--no-warmup to disable)
[34m0.11.140.245[0m [33mD set_warmup: value = 1
[0m[34m0.11.140.287[0m [32mI [0m[MTP-DIAG] [??] graph REBUILD (ubatch.n_tokens=2, n_outputs=1)
[34m0.11.140.639[0m [32mI [0m[MTP-DIAG] [??] graph build time: 0.347 ms
[34m0.11.141.071[0m [32mI [0m[MTP-DIAG] [??] graph alloc time: 0.431 ms
[34m0.11.141.089[0m [32mI [0m[MTP-DIAG] [??] graph set inputs time: 0.017 ms, reused=0
[34m0.11.151.509[0m [32mI [0m[MTP-DIAG] SYCL graph_compute: use_sycl_graph=0, g_ggml_sycl_disable_graph=1
[34m0.11.396.053[0m [32mI [0m[MTP-DIAG] [??] graph compute time: 254.959 ms
[34m0.11.563.135[0m [33mD set_warmup: value = 0
[0m[34m0.11.563.152[0m [32mI [0msrv    load_model: initializing slots, n_slots = 1
[34m0.11.574.557[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 1)
[34m0.11.574.565[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.005 ms, reused=1
[34m0.11.581.786[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 7.219 ms
[34m0.11.727.467[0m [32mI [0mcommon_context_can_seq_rm: the context does not support partial sequence removal
[34m0.11.739.088[0m [35mW srv    load_model: speculative decoding will use checkpoints
[0m[34m0.11.739.092[0m [35mW common_speculative_init: no implementations specified for speculative decoding
[0m[34m0.11.739.094[0m [32mI [0mslot   load_model: id  0 | task -1 | new slot, n_ctx = 224256
[34m0.11.739.095[0m [33mD slot        reset: id  0 | task -1 | 
[0m[34m0.11.739.133[0m [32mI [0msrv    load_model: prompt cache is enabled, size limit: 8192 MiB
[34m0.11.739.133[0m [32mI [0msrv    load_model: use `--cache-ram 0` to disable the prompt cache
[34m0.11.739.133[0m [32mI [0msrv    load_model: for more info see https://github.com/ggml-org/llama.cpp/pull/16391
[34m0.11.742.231[0m [35mW srv          init: --cache-idle-slots requires --kv-unified, disabling
[0m[34m0.11.744.814[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.744.816[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.744.816[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.746.540[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.747.797[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.749.460[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.750.274[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.753.235[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.754.057[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.754.058[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.754.058[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.754.059[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.754.059[0m [33mD content_mode: PLAIN
[0m[34m0.11.754.059[0m [33mD content_start: ''
[0m[34m0.11.754.059[0m [33mD content_end: ''
[0m[34m0.11.754.059[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.754.059[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.754.059[0m [33mD supports_tools: true
[0m[34m0.11.754.059[0m [33mD supports_parallel_calls: true
[0m[34m0.11.754.060[0m [33mD tool_section_start: ''
[0m[34m0.11.754.060[0m [33mD tool_section_end: ''
[0m[34m0.11.754.060[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.754.060[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.754.060[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.754.060[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.754.060[0m [33mD func_close: '</function>
'
[0m[34m0.11.754.060[0m [33mD call_id_prefix: ''
[0m[34m0.11.754.060[0m [33mD call_id_suffix: ''
[0m[34m0.11.754.060[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.754.060[0m [33mD args_start: ''
[0m[34m0.11.754.060[0m [33mD args_end: ''
[0m[34m0.11.754.061[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.754.061[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.754.061[0m [33mD arg_value_prefix: ''
[0m[34m0.11.754.061[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.754.061[0m [33mD name_field: 'name'
[0m[34m0.11.754.061[0m [33mD args_field: 'arguments'
[0m[34m0.11.754.061[0m [33mD id_field: ''
[0m[34m0.11.754.061[0m [33mD gen_id_field: ''
[0m[34m0.11.754.061[0m [33mD parameter_order: ''
[0m[34m0.11.754.061[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.755.185[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Epsilon, Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.755.189[0m [32mI [0minit: chat template, example_format: '<|im_start|>system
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
[34m0.11.755.208[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.755.209[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.755.209[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.756.677[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.757.919[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.759.541[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.760.361[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.763.306[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.764.113[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.764.113[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.764.114[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.764.114[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.764.114[0m [33mD content_mode: PLAIN
[0m[34m0.11.764.114[0m [33mD content_start: ''
[0m[34m0.11.764.114[0m [33mD content_end: ''
[0m[34m0.11.764.114[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.764.114[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.764.114[0m [33mD supports_tools: true
[0m[34m0.11.764.115[0m [33mD supports_parallel_calls: true
[0m[34m0.11.764.115[0m [33mD tool_section_start: ''
[0m[34m0.11.764.115[0m [33mD tool_section_end: ''
[0m[34m0.11.764.115[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.764.115[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.764.115[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.764.115[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.764.115[0m [33mD func_close: '</function>
'
[0m[34m0.11.764.115[0m [33mD call_id_prefix: ''
[0m[34m0.11.764.115[0m [33mD call_id_suffix: ''
[0m[34m0.11.764.115[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.764.115[0m [33mD args_start: ''
[0m[34m0.11.764.115[0m [33mD args_end: ''
[0m[34m0.11.764.116[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.764.116[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.764.116[0m [33mD arg_value_prefix: ''
[0m[34m0.11.764.116[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.764.116[0m [33mD name_field: 'name'
[0m[34m0.11.764.116[0m [33mD args_field: 'arguments'
[0m[34m0.11.764.116[0m [33mD id_field: ''
[0m[34m0.11.764.116[0m [33mD gen_id_field: ''
[0m[34m0.11.764.116[0m [33mD parameter_order: ''
[0m[34m0.11.764.116[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.764.669[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.764.672[0m [32mI [0msrv          init: init: chat template, thinking = 1
[34m0.11.765.138[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.765.138[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.765.138[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.766.624[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.767.861[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.769.498[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.770.310[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.773.303[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.774.123[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.774.124[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.774.124[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.774.124[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.774.124[0m [33mD content_mode: PLAIN
[0m[34m0.11.774.124[0m [33mD content_start: ''
[0m[34m0.11.774.124[0m [33mD content_end: ''
[0m[34m0.11.774.124[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.774.125[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.774.125[0m [33mD supports_tools: true
[0m[34m0.11.774.125[0m [33mD supports_parallel_calls: true
[0m[34m0.11.774.125[0m [33mD tool_section_start: ''
[0m[34m0.11.774.125[0m [33mD tool_section_end: ''
[0m[34m0.11.774.125[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.774.125[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.774.125[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.774.125[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.774.125[0m [33mD func_close: '</function>
'
[0m[34m0.11.774.125[0m [33mD call_id_prefix: ''
[0m[34m0.11.774.125[0m [33mD call_id_suffix: ''
[0m[34m0.11.774.126[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.774.126[0m [33mD args_start: ''
[0m[34m0.11.774.126[0m [33mD args_end: ''
[0m[34m0.11.774.126[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.774.126[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.774.126[0m [33mD arg_value_prefix: ''
[0m[34m0.11.774.126[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.774.126[0m [33mD name_field: 'name'
[0m[34m0.11.774.126[0m [33mD args_field: 'arguments'
[0m[34m0.11.774.126[0m [33mD id_field: ''
[0m[34m0.11.774.126[0m [33mD gen_id_field: ''
[0m[34m0.11.774.126[0m [33mD parameter_order: ''
[0m[34m0.11.774.127[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.774.680[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.774.697[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.774.697[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.774.697[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.776.177[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.777.461[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.779.131[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.779.974[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.783.039[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.783.879[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.783.880[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.783.880[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.783.880[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.783.880[0m [33mD content_mode: PLAIN
[0m[34m0.11.783.880[0m [33mD content_start: ''
[0m[34m0.11.783.880[0m [33mD content_end: ''
[0m[34m0.11.783.880[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.783.881[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.783.881[0m [33mD supports_tools: true
[0m[34m0.11.783.881[0m [33mD supports_parallel_calls: true
[0m[34m0.11.783.881[0m [33mD tool_section_start: ''
[0m[34m0.11.783.881[0m [33mD tool_section_end: ''
[0m[34m0.11.783.881[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.783.881[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.783.881[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.783.881[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.783.881[0m [33mD func_close: '</function>
'
[0m[34m0.11.783.881[0m [33mD call_id_prefix: ''
[0m[34m0.11.783.881[0m [33mD call_id_suffix: ''
[0m[34m0.11.783.882[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.783.882[0m [33mD args_start: ''
[0m[34m0.11.783.882[0m [33mD args_end: ''
[0m[34m0.11.783.882[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.783.882[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.783.882[0m [33mD arg_value_prefix: ''
[0m[34m0.11.783.882[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.783.882[0m [33mD name_field: 'name'
[0m[34m0.11.783.882[0m [33mD args_field: 'arguments'
[0m[34m0.11.783.882[0m [33mD id_field: ''
[0m[34m0.11.783.882[0m [33mD gen_id_field: ''
[0m[34m0.11.783.882[0m [33mD parameter_order: ''
[0m[34m0.11.783.883[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.784.438[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.784.504[0m [33mD res  add_waiting_: add task 0 to waiting list. current waiting = 0 (before add)
[0m[34m0.11.784.505[0m [33mD que          post: new task, id = 0, front = 0
[0m[34m0.11.784.562[0m [33mD que    start_loop: processing new tasks
[0m[34m0.11.784.566[0m [33mD que    start_loop: processing task, id = 0
[0m[34m0.11.784.689[0m [32mI [0mslot get_availabl: id  0 | task -1 | selected slot by LRU, t_last = -1
[34m0.11.784.691[0m [32mI [0msrv  get_availabl: updating prompt cache
[34m0.11.784.695[0m [32mI [0msrv          load:  - looking for better prompt, base f_keep = -1.000, sim = 0.000
[34m0.11.784.698[0m [32mI [0msrv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 224256 tokens, 8589934592 est)
[34m0.11.784.699[0m [32mI [0msrv  get_availabl: prompt cache update took 0.01 ms
[34m0.11.784.720[0m [33mD slot launch_slot_: id  0 | task -1 | launching slot : {"id":0,"n_ctx":224256,"speculative":false,"is_processing":false}
[0m[34m0.11.784.735[0m [33mD common_sampler_init: prefill token: 248045 = <|im_start|>
[0m[34m0.11.784.737[0m [33mD common_sampler_init: prefill token: 74455 = assistant
[0m[34m0.11.784.738[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.11.784.738[0m [33mD common_sampler_init: prefill token: 248068 = <think>
[0m[34m0.11.784.738[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.11.784.757[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler chain: logits -> ?penalties -> ?dry -> ?top-n-sigma -> top-k -> ?typical -> top-p -> min-p -> ?xtc -> temp-ext -> dist 
[34m0.11.784.764[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler params: 
	repeat_last_n = 64, repeat_penalty = 1.000, frequency_penalty = 0.000, presence_penalty = 0.000
	dry_multiplier = 0.000, dry_base = 1.750, dry_allowed_length = 2, dry_penalty_last_n = -1
	top_k = 40, top_p = 0.950, min_p = 0.050, xtc_probability = 0.000, xtc_threshold = 0.100, typical_p = 1.000, top_n_sigma = -1.000, temp = 0.800
	mirostat = 0, mirostat_lr = 0.100, mirostat_ent = 5.000, adaptive_target = -1.000, adaptive_decay = 0.900
[34m0.11.784.765[0m [32mI [0mslot launch_slot_: id  0 | task 0 | processing task, is_child = 0
[34m0.11.784.766[0m [33mD que    start_loop: update slots
[0m[34m0.11.784.767[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.11.784.767[0m [33mD que          post: new task, id = 1, front = 0
[0m[34m0.11.784.776[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.001 ms
[34m0.11.784.778[0m [32mI [0mslot update_slots: id  0 | task 0 | new prompt, n_ctx_slot = 224256, n_keep = 0, task.n_tokens = 18
[34m0.11.784.782[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
[34m0.11.785.003[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = -1, pos_max = -1
[0m[34m0.11.785.004[0m [33mD srv  update_slots: decoding batch, n_tokens = 14
[0m[34m0.11.785.006[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.11.785.007[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.11.785.008[0m [33mD set_embeddings: value = 0
[0m[34m0.11.785.070[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=14, n_outputs=0)
[34m0.11.785.715[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 0.587 ms
[34m0.11.786.503[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 0.785 ms
[34m0.11.786.522[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.016 ms, reused=1
[34m0.12.151.066[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 364.538 ms
[34m0.12.151.075[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 366.064 ms (n_tokens=14)
[34m0.12.151.078[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.003 ms
[34m0.12.151.079[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.151.080[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.151.080[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.151.084[0m [33mD que    start_loop: processing task, id = 1
[0m[34m0.12.151.085[0m [33mD que    start_loop: update slots
[0m[34m0.12.151.085[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.151.086[0m [33mD que          post: new task, id = 2, front = 0
[0m[34m0.12.151.088[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.151.090[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 14, memory_seq_rm [14, end)
[34m0.12.151.214[0m [32mI [0mslot init_sampler: id  0 | task 0 | init sampler, took 0.01 ms, tokens: text = 18, total = 18
[34m0.12.151.215[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = 13, pos_max = 13
[0m[34m0.12.151.216[0m [33mD srv  update_slots: decoding batch, n_tokens = 4
[0m[34m0.12.151.217[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.151.217[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.151.218[0m [33mD set_embeddings: value = 0
[0m[34m0.12.151.247[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=4, n_outputs=1)
[34m0.12.151.659[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 0.368 ms
[34m0.12.152.151[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 0.489 ms
[34m0.12.152.157[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.004 ms, reused=1
[34m0.12.436.934[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 284.773 ms
[34m0.12.723.637[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 572.416 ms (n_tokens=4)
[34m0.12.723.639[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.724.048[0m [33mD [MTP-DIAG] set_logits[idx=3]: 0.384 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.724.049[0m [33mD [MTP-DIAG] common_sampler_sample[idx=3]: synchronize=0.010 ms, set_logits=0.397 ms
[0m[34m0.12.724.178[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.724.181[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.724.185[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 1, n_remaining = 15, next token:  8160 'Here'
[0m[34m0.12.724.186[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.724.187[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.724.187[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.724.190[0m [33mD que    start_loop: processing task, id = 2
[0m[34m0.12.724.191[0m [33mD que    start_loop: update slots
[0m[34m0.12.724.191[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.724.192[0m [33mD que          post: new task, id = 3, front = 0
[0m[34m0.12.724.194[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.724.196[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=8160, n_ctx = 224256, n_tokens = 18, truncated = 0
[0m[34m0.12.724.198[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.724.199[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.724.199[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.724.200[0m [33mD set_embeddings: value = 0
[0m[34m0.12.724.224[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.12.724.721[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 0.458 ms
[34m0.12.725.204[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 0.481 ms
[34m0.12.725.210[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.004 ms, reused=1
[34m0.12.739.664[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 14.449 ms
[34m0.13.126.036[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 401.832 ms (n_tokens=1)
[34m0.13.126.038[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.127.511[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.206 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.127.513[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=1.257 ms, set_logits=0.216 ms
[0m[34m0.13.127.678[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.127.679[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.127.681[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 2, n_remaining = 14, next token:   579 ''s'
[0m[34m0.13.127.681[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.127.682[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.127.682[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.127.685[0m [33mD que    start_loop: processing task, id = 3
[0m[34m0.13.127.686[0m [33mD que    start_loop: update slots
[0m[34m0.13.127.686[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.127.687[0m [33mD que          post: new task, id = 4, front = 0
[0m[34m0.13.127.691[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.127.692[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=579, n_ctx = 224256, n_tokens = 19, truncated = 0
[0m[34m0.13.127.693[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.127.695[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.127.695[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.127.695[0m [33mD set_embeddings: value = 0
[0m[34m0.13.127.751[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 2)
[34m0.13.127.755[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.004 ms, reused=1
[34m0.13.133.413[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.656 ms
[34m0.13.174.909[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 47.208 ms (n_tokens=1)
[34m0.13.174.910[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.175.028[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.111 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.175.030[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.005 ms, set_logits=0.114 ms
[0m[34m0.13.175.170[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.175.171[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.175.172[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 3, n_remaining = 13, next token:   264 ' a'
[0m[34m0.13.175.172[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.175.173[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.175.173[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.175.174[0m [33mD que    start_loop: processing task, id = 4
[0m[34m0.13.175.175[0m [33mD que    start_loop: update slots
[0m[34m0.13.175.175[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.175.176[0m [33mD que          post: new task, id = 5, front = 0
[0m[34m0.13.175.177[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.175.178[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=264, n_ctx = 224256, n_tokens = 20, truncated = 0
[0m[34m0.13.175.178[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.175.179[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.175.179[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.175.180[0m [33mD set_embeddings: value = 0
[0m[34m0.13.175.195[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 3)
[34m0.13.175.198[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.13.180.681[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.482 ms
[34m0.13.223.033[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 47.852 ms (n_tokens=1)
[34m0.13.223.034[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.223.148[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.109 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.223.149[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.111 ms
[0m[34m0.13.223.261[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.223.262[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.223.263[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 4, n_remaining = 12, next token:  7047 ' thinking'
[0m[34m0.13.223.263[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.223.263[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.223.263[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.223.264[0m [33mD que    start_loop: processing task, id = 5
[0m[34m0.13.223.265[0m [33mD que    start_loop: update slots
[0m[34m0.13.223.265[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.223.266[0m [33mD que          post: new task, id = 6, front = 0
[0m[34m0.13.223.267[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.223.267[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=7047, n_ctx = 224256, n_tokens = 21, truncated = 0
[0m[34m0.13.223.267[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.223.268[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.223.268[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.223.268[0m [33mD set_embeddings: value = 0
[0m[34m0.13.223.281[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 4)
[34m0.13.223.283[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.228.650[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.367 ms
[34m0.13.271.842[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 48.573 ms (n_tokens=1)
[34m0.13.271.843[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.271.973[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.123 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.271.974[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.126 ms
[0m[34m0.13.272.101[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.272.101[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.272.102[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 5, n_remaining = 11, next token:  1817 ' process'
[0m[34m0.13.272.103[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.272.103[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.272.103[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.272.104[0m [33mD que    start_loop: processing task, id = 6
[0m[34m0.13.272.104[0m [33mD que    start_loop: update slots
[0m[34m0.13.272.104[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.272.105[0m [33mD que          post: new task, id = 7, front = 0
[0m[34m0.13.272.106[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.272.106[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=1817, n_ctx = 224256, n_tokens = 22, truncated = 0
[0m[34m0.13.272.106[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.272.106[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.272.107[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.272.107[0m [33mD set_embeddings: value = 0
[0m[34m0.13.272.118[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 5)
[34m0.13.272.120[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.277.556[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.435 ms
[34m0.13.320.999[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 48.892 ms (n_tokens=1)
[34m0.13.321.000[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.321.118[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.111 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.321.119[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.114 ms
[0m[34m0.13.321.251[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.321.252[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.321.253[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 6, n_remaining = 10, next token:    25 ':'
[0m[34m0.13.321.253[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.321.254[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.321.254[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.321.255[0m [33mD que    start_loop: processing task, id = 7
[0m[34m0.13.321.255[0m [33mD que    start_loop: update slots
[0m[34m0.13.321.255[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.321.256[0m [33mD que          post: new task, id = 8, front = 0
[0m[34m0.13.321.257[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.321.261[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=25, n_ctx = 224256, n_tokens = 23, truncated = 0
[0m[34m0.13.321.261[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.321.261[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.321.262[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.321.262[0m [33mD set_embeddings: value = 0
[0m[34m0.13.321.285[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 6)
[34m0.13.321.288[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.326.645[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.356 ms
[34m0.13.370.375[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.113 ms (n_tokens=1)
[34m0.13.370.376[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.370.504[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.121 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.370.505[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.124 ms
[0m[34m0.13.370.626[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.370.626[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.370.627[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 7, n_remaining = 9, next token:   271 '

'
[0m[34m0.13.370.628[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.370.628[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.370.628[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.370.629[0m [33mD que    start_loop: processing task, id = 8
[0m[34m0.13.370.629[0m [33mD que    start_loop: update slots
[0m[34m0.13.370.629[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.370.630[0m [33mD que          post: new task, id = 9, front = 0
[0m[34m0.13.370.631[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.370.631[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=271, n_ctx = 224256, n_tokens = 24, truncated = 0
[0m[34m0.13.370.631[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.370.632[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.370.632[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.370.632[0m [33mD set_embeddings: value = 0
[0m[34m0.13.370.657[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 7)
[34m0.13.370.659[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.13.376.086[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.427 ms
[34m0.13.419.793[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.160 ms (n_tokens=1)
[34m0.13.419.794[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.419.918[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.111 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.419.919[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.121 ms
[0m[34m0.13.420.039[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.420.039[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.420.040[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 8, n_remaining = 8, next token:    16 '1'
[0m[34m0.13.420.041[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.420.041[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.420.041[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.420.042[0m [33mD que    start_loop: processing task, id = 9
[0m[34m0.13.420.042[0m [33mD que    start_loop: update slots
[0m[34m0.13.420.042[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.420.043[0m [33mD que          post: new task, id = 10, front = 0
[0m[34m0.13.420.043[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.420.044[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=16, n_ctx = 224256, n_tokens = 25, truncated = 0
[0m[34m0.13.420.044[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.420.044[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.420.044[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.420.044[0m [33mD set_embeddings: value = 0
[0m[34m0.13.420.053[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 8)
[34m0.13.420.055[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.13.425.441[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.384 ms
[34m0.13.469.358[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.312 ms (n_tokens=1)
[34m0.13.469.358[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.469.472[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.109 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.469.473[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.111 ms
[0m[34m0.13.469.617[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.469.618[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.469.620[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 9, n_remaining = 7, next token:    13 '.'
[0m[34m0.13.469.620[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.469.620[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.469.620[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.469.621[0m [33mD que    start_loop: processing task, id = 10
[0m[34m0.13.469.621[0m [33mD que    start_loop: update slots
[0m[34m0.13.469.622[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.469.622[0m [33mD que          post: new task, id = 11, front = 0
[0m[34m0.13.469.623[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.469.623[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=13, n_ctx = 224256, n_tokens = 26, truncated = 0
[0m[34m0.13.469.623[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.469.624[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.469.624[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.469.624[0m [33mD set_embeddings: value = 0
[0m[34m0.13.469.634[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 9)
[34m0.13.469.636[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.475.362[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.724 ms
[34m0.13.518.945[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.319 ms (n_tokens=1)
[34m0.13.518.947[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.001 ms
[34m0.13.519.072[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.119 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.519.073[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.122 ms
[0m[34m0.13.519.204[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.519.204[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.519.209[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 10, n_remaining = 6, next token:   220 ' '
[0m[34m0.13.519.210[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.519.210[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.519.211[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.519.212[0m [33mD que    start_loop: processing task, id = 11
[0m[34m0.13.519.212[0m [33mD que    start_loop: update slots
[0m[34m0.13.519.212[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.519.213[0m [33mD que          post: new task, id = 12, front = 0
[0m[34m0.13.519.214[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.519.215[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=220, n_ctx = 224256, n_tokens = 27, truncated = 0
[0m[34m0.13.519.215[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.519.216[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.519.216[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.519.217[0m [33mD set_embeddings: value = 0
[0m[34m0.13.519.232[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 10)
[34m0.13.519.235[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.524.698[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.463 ms
[34m0.13.568.533[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.315 ms (n_tokens=1)
[34m0.13.568.533[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.568.651[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.111 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.568.652[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.114 ms
[0m[34m0.13.568.767[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.568.767[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.568.768[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 11, n_remaining = 5, next token:  2972 ' **'
[0m[34m0.13.568.768[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.568.769[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.568.769[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.568.770[0m [33mD que    start_loop: processing task, id = 12
[0m[34m0.13.568.770[0m [33mD que    start_loop: update slots
[0m[34m0.13.568.770[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.568.771[0m [33mD que          post: new task, id = 13, front = 0
[0m[34m0.13.568.771[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.568.772[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2972, n_ctx = 224256, n_tokens = 28, truncated = 0
[0m[34m0.13.568.772[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.568.772[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.568.772[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.568.773[0m [33mD set_embeddings: value = 0
[0m[34m0.13.568.783[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 11)
[34m0.13.568.786[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.574.226[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.439 ms
[34m0.13.618.078[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.304 ms (n_tokens=1)
[34m0.13.618.079[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.618.193[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.109 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.618.199[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.111 ms
[0m[34m0.13.618.329[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.618.329[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.618.330[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 12, n_remaining = 4, next token:  2014 'An'
[0m[34m0.13.618.331[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.618.331[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.618.331[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.618.332[0m [33mD que    start_loop: processing task, id = 13
[0m[34m0.13.618.332[0m [33mD que    start_loop: update slots
[0m[34m0.13.618.333[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.618.333[0m [33mD que          post: new task, id = 14, front = 0
[0m[34m0.13.618.334[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.618.334[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2014, n_ctx = 224256, n_tokens = 29, truncated = 0
[0m[34m0.13.618.334[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.618.335[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.618.335[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.618.335[0m [33mD set_embeddings: value = 0
[0m[34m0.13.618.347[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 12)
[34m0.13.618.363[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.016 ms, reused=1
[34m0.13.623.735[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.371 ms
[34m0.13.667.729[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.393 ms (n_tokens=1)
[34m0.13.667.731[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.667.870[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.133 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.667.871[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.136 ms
[0m[34m0.13.668.001[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.668.002[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.668.003[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 13, n_remaining = 3, next token: 53983 'alyze'
[0m[34m0.13.668.004[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.668.004[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.668.004[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.668.006[0m [33mD que    start_loop: processing task, id = 14
[0m[34m0.13.668.006[0m [33mD que    start_loop: update slots
[0m[34m0.13.668.006[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.668.007[0m [33mD que          post: new task, id = 15, front = 0
[0m[34m0.13.668.008[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.668.009[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=53983, n_ctx = 224256, n_tokens = 30, truncated = 0
[0m[34m0.13.668.009[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.668.009[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.668.010[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.668.010[0m [33mD set_embeddings: value = 0
[0m[34m0.13.668.038[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 13)
[34m0.13.668.041[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.673.391[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.348 ms
[34m0.13.717.528[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.518 ms (n_tokens=1)
[34m0.13.717.529[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.717.645[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.111 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.717.646[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.114 ms
[0m[34m0.13.717.776[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.717.777[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.717.778[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 14, n_remaining = 2, next token:  2570 ' User'
[0m[34m0.13.717.778[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.717.779[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.717.779[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.717.780[0m [33mD que    start_loop: processing task, id = 15
[0m[34m0.13.717.780[0m [33mD que    start_loop: update slots
[0m[34m0.13.717.780[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.717.780[0m [33mD que          post: new task, id = 16, front = 0
[0m[34m0.13.717.785[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.717.786[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2570, n_ctx = 224256, n_tokens = 31, truncated = 0
[0m[34m0.13.717.786[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.717.787[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.717.787[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.717.787[0m [33mD set_embeddings: value = 0
[0m[34m0.13.717.812[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 14)
[34m0.13.717.813[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.723.167[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.353 ms
[34m0.13.767.212[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.424 ms (n_tokens=1)
[34m0.13.767.213[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.767.332[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.113 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.767.333[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.003 ms, set_logits=0.116 ms
[0m[34m0.13.767.469[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.767.470[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.767.470[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 15, n_remaining = 1, next token:  5396 ' Input'
[0m[34m0.13.767.471[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.767.471[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.767.471[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.767.472[0m [33mD que    start_loop: processing task, id = 16
[0m[34m0.13.767.472[0m [33mD que    start_loop: update slots
[0m[34m0.13.767.472[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.767.473[0m [33mD que          post: new task, id = 17, front = 0
[0m[34m0.13.767.474[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.767.474[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=5396, n_ctx = 224256, n_tokens = 32, truncated = 0
[0m[34m0.13.767.474[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.767.475[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.767.475[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.767.475[0m [33mD set_embeddings: value = 0
[0m[34m0.13.767.486[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 15)
[34m0.13.767.487[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.772.915[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.407 ms
[34m0.13.816.918[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.442 ms (n_tokens=1)
[34m0.13.816.919[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.817.035[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.109 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.817.036[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.004 ms, set_logits=0.112 ms
[0m[34m0.13.817.145[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.817.145[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.817.146[0m [33mD slot process_toke: id  0 | task 0 | stopped by limit, n_decoded = 16, n_predict = 16
[0m[34m0.13.817.148[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 16, n_remaining = 0, next token: 64700 ':**'
[0m[34m0.13.817.151[0m [32mI [0mslot print_timing: id  0 | task 0 | prompt eval time =     939.39 ms /    18 tokens (   52.19 ms per token,    19.16 tokens per second)
[34m0.13.817.152[0m [32mI [0mslot print_timing: id  0 | task 0 |        eval time =    1092.97 ms /    16 tokens (   68.31 ms per token,    14.64 tokens per second)
[34m0.13.817.153[0m [32mI [0mslot print_timing: id  0 | task 0 |       total time =    2032.37 ms /    34 tokens
[34m0.13.817.154[0m [32mI [0mslot print_timing: id  0 | task 0 |    graphs reused =         15
[34m0.13.817.166[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.817.166[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.817.168[0m [32mI [0mslot      release: id  0 | task 0 | stop processing: n_tokens = 33, truncated = 0
[34m0.13.817.168[0m [33mD slot        reset: id  0 | task 0 | 
[0m[34m0.13.817.170[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.817.170[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.817.170[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.817.171[0m [33mD que    start_loop: processing task, id = 17
[0m[34m0.13.817.172[0m [33mD que    start_loop: update slots
[0m[34m0.13.817.172[0m [32mI [0msrv  update_slots: all slots are idle
[34m0.13.817.172[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.817.258[0m [33mD Parsed message: {"role":"assistant","content":"","reasoning_content":"Here's a thinking process:\n\n1.  **Analyze User Input:**"}
[0m[34m0.13.817.267[0m [33mD res  remove_waiti: remove task 0 from waiting list. current waiting = 1 (before remove)
[0m[34m0.13.817.269[0m [33mD srv          stop: all tasks already finished, no need to cancel
[0m[34m0.20.326.843[0m [33mD que    start_loop: processing new tasks
[0m[34m0.20.326.852[0m [33mD que    start_loop: terminate
[0m