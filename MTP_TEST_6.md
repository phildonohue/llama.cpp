[34m0.00.278.818[0m [32mI [0msrv    load_model: loading model '/home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf'
[34m0.00.278.867[0m [32mI [0mcommon_init_result: fitting params to device memory ...
[34m0.00.278.868[0m [32mI [0mcommon_init_result: (for bugs during this step try to reproduce them with -fit off, or provide --verbose logs if the bug only occurs with -fit on)
[34m0.00.278.875[0m [32mI [0mcommon_params_fit_impl: getting device memory data for initial parameters:
[34m0.00.321.583[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.321.632[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.321.639[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.321.639[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.321.640[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.321.643[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.321.644[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.321.644[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.321.644[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.321.645[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.321.645[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.321.645[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.321.646[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.321.646[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.321.647[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.321.647[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.321.648[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.321.649[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.321.658[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.321.658[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.321.658[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.321.658[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.321.659[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.321.659[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.321.659[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.321.661[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.321.662[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.321.662[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.321.662[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.321.663[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.321.663[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.321.663[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.321.663[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.321.663[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.321.664[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.321.664[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.321.664[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.321.664[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.321.665[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.321.665[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.339.005[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.343.492[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.360.063[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.360.064[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.360.064[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.360.064[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.360.065[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.360.066[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.360.067[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.360.067[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.360.067[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.360.068[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.360.068[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.360.068[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.360.071[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.360.071[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.360.071[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.360.072[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.360.072[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.360.074[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.360.075[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.360.104[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.360.506[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32572 MiB free
[34m0.00.431.931[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.445.510[0m [32mI [0mload: 0 unused tokens
[34m0.00.445.520[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.445.521[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.445.521[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.445.521[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.445.522[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.445.522[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.445.522[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.445.522[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.445.523[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.445.523[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.445.755[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.446.975[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.447.046[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.447.219[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.449.352[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.449.719[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.452.880[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.457.153[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.458.309[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.459.194[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.459.866[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.460.743[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.468.739[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.468.741[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.468.741[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.468.741[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.468.742[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.468.742[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.469.078[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.515.532[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.515.543[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.515.543[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.515.543[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.515.543[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.515.543[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.515.544[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.515.544[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.515.550[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.515.552[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.515.552[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.515.552[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.515.553[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.515.553[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.515.553[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.515.554[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.515.555[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.515.556[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.515.557[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.515.557[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.515.558[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.515.558[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.515.558[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.515.558[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.515.558[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.515.559[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.515.559[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.515.560[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.515.560[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.515.560[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.515.560[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.515.560[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.515.560[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.515.560[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.515.561[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.515.561[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.515.561[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.515.562[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.515.562[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.515.562[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.515.562[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.515.562[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.515.562[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.515.562[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.515.562[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.515.563[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.515.563[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.515.563[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.515.563[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.515.565[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.515.565[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.515.565[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.515.565[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.515.565[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.515.565[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.515.565[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.515.566[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.515.566[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.515.566[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.515.566[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.515.566[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.515.566[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.515.566[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.515.566[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.515.567[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.515.567[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.515.567[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.515.567[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.515.567[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.515.568[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.515.942[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.944[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.944[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.944[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.944[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.944[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.944[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.945[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.945[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.945[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.945[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.945[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.945[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.945[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.945[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.946[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.946[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.946[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.946[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.946[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.946[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.946[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.946[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.947[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.947[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.947[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.947[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.947[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.947[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.947[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.947[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.947[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.948[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.948[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.948[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.948[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.948[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.948[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.948[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.948[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.948[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.949[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.949[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.949[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.949[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.949[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.949[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.949[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.949[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.949[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.950[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.950[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.950[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.950[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.950[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.950[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.950[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.950[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.950[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.951[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.951[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.951[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.951[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.951[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.951[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.515.951[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.516.015[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.516.022[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.516.039[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.516.043[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.516.047[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.516.050[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.516.053[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.516.058[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.516.062[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.516.065[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.516.067[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.516.070[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.516.073[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.516.076[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.516.078[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.516.082[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.516.084[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.516.087[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.516.091[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.516.093[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.516.096[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.516.099[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.516.102[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.516.108[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.516.110[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.516.113[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.516.117[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.516.120[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.516.122[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.516.125[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.516.128[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.516.140[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.516.143[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.516.146[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.516.148[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.516.151[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.516.153[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.516.157[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.516.160[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.516.162[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.516.165[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.516.168[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.516.170[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.516.173[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.516.175[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.516.178[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.516.181[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.516.186[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.516.189[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.516.192[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.516.198[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.516.200[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.516.203[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.516.206[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.516.209[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.516.211[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.516.214[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.516.217[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.516.220[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.516.223[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.516.226[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.516.229[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.516.231[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.516.234[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.516.236[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.516.239[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.516.241[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.516.244[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.516.246[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.516.249[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.516.252[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.516.255[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.516.258[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.516.260[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.516.263[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.516.265[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.516.268[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.516.270[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.516.273[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.516.275[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.516.278[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.516.280[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.516.284[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.516.286[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.516.289[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.516.291[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.516.294[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.516.296[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.516.299[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.516.301[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.516.304[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.516.306[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.516.309[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.516.312[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.516.315[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.516.318[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.516.320[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.516.322[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.516.325[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.516.328[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.516.331[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.516.334[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.516.337[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.516.342[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.516.346[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.516.348[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.516.351[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.516.353[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.516.356[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.516.359[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.516.361[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.516.364[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.516.367[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.516.370[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.516.372[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.516.376[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.516.378[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.516.381[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.516.383[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.516.386[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.516.388[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.516.391[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.516.393[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.516.395[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.516.399[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.516.401[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.516.405[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.516.407[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.516.410[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.516.412[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.516.415[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.516.417[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.516.420[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.516.422[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.516.425[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.516.427[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.516.430[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.516.433[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.516.437[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.516.440[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.516.442[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.516.445[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.516.448[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.516.450[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.516.453[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.516.456[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.516.459[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.516.462[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.516.465[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.516.468[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.516.470[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.516.473[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.516.476[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.516.480[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.516.482[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.516.485[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.516.490[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.516.493[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.516.496[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.516.499[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.516.502[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.516.504[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.516.507[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.516.510[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.516.513[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.516.515[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.516.518[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.516.520[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.516.523[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.516.525[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.516.528[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.516.532[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.516.534[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.516.537[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.516.539[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.516.542[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.516.544[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.516.547[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.516.550[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.516.552[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.516.555[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.516.557[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.516.561[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.516.563[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.516.566[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.516.569[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.516.571[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.516.574[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.516.576[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.516.578[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.516.581[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.516.584[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.516.586[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.516.590[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.516.593[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.516.595[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.516.598[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.516.600[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.516.609[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.516.611[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.516.614[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.516.617[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.516.619[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.516.622[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.516.625[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.516.628[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.516.632[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.516.635[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.516.638[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.516.643[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.516.646[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.516.649[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.516.651[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.516.654[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.516.656[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.516.660[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.516.662[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.516.665[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.516.668[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.516.670[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.516.673[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.516.676[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.516.678[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.516.681[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.516.684[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.516.686[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.516.689[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.516.692[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.516.695[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.516.697[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.516.700[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.516.703[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.516.705[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.516.708[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.516.711[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.516.713[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.516.716[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.516.719[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.516.722[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.516.725[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.516.727[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.516.730[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.516.732[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.516.735[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.516.737[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.516.740[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.516.743[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.516.746[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.516.749[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.516.752[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.516.754[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.516.757[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.516.759[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.516.762[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.516.765[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.516.767[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.516.770[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.516.772[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.516.775[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.516.779[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.516.782[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.516.785[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.516.790[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.516.793[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.516.795[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.516.798[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.516.801[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.516.803[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.516.806[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.516.809[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.516.811[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.516.815[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.516.817[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.516.820[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.516.822[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.516.825[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.516.828[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.516.830[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.516.833[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.516.835[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.516.838[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.516.840[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.516.844[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.516.847[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.516.849[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.516.852[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.516.854[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.516.857[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.516.860[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.516.862[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.516.865[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.516.867[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.516.870[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.516.873[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.516.876[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.516.878[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.516.881[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.516.884[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.516.886[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.516.889[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.516.892[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.516.894[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.516.897[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.516.899[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.516.903[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.516.905[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.516.908[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.516.910[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.516.913[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.516.915[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.516.918[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.516.921[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.516.925[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.516.927[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.516.930[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.516.936[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.516.939[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.516.942[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.516.944[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.516.947[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.516.949[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.516.952[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.516.955[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.516.957[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.516.960[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.516.963[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.516.966[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.516.968[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.516.971[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.516.974[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.516.976[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.516.979[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.516.981[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.516.984[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.516.986[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.516.989[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.516.991[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.516.994[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.516.997[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.517.000[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.517.003[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.517.005[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.517.008[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.517.011[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.517.013[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.517.016[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.517.018[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.517.021[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.517.023[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.517.027[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.517.030[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.517.032[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.517.035[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.517.037[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.517.040[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.517.043[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.517.045[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.517.048[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.517.050[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.517.053[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.517.056[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.517.059[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.517.061[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.517.064[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.517.067[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.517.070[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.517.073[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.517.075[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.517.081[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.517.084[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.517.087[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.517.092[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.517.094[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.517.097[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.517.099[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.517.102[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.517.105[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.517.107[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.517.111[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.517.113[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.517.116[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.517.118[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.517.122[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.517.124[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.517.127[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.517.130[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.517.132[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.517.135[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.517.138[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.517.141[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.517.143[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.517.146[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.517.149[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.517.153[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.517.155[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.517.158[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.517.161[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.517.164[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.517.167[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.517.169[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.517.172[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.517.175[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.517.178[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.517.181[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.517.185[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.517.187[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.517.190[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.517.193[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.517.195[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.517.198[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.517.201[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.517.204[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.517.206[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.517.209[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.517.212[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.517.215[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.517.218[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.517.221[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.517.224[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.517.227[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.517.230[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.517.236[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.517.239[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.517.241[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.517.244[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.517.247[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.517.250[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.517.253[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.517.256[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.517.259[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.517.262[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.517.265[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.517.267[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.517.270[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.517.273[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.517.275[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.517.278[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.517.281[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.517.284[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.517.287[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.517.290[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.517.292[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.517.295[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.517.298[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.517.301[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.517.304[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.517.306[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.517.309[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.517.312[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.517.315[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.517.318[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.517.321[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.517.324[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.517.326[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.517.329[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.517.332[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.517.334[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.517.337[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.517.340[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.517.343[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.517.347[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.517.349[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.517.352[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.517.355[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.517.358[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.517.361[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.517.363[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.517.366[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.517.369[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.517.372[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.517.374[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.517.379[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.517.382[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.517.384[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.517.391[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.517.393[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.517.396[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.517.399[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.517.402[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.517.404[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.517.407[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.517.410[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.517.413[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.517.416[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.517.419[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.517.422[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.517.424[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.517.427[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.517.430[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.517.432[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.517.435[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.517.438[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.517.440[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.517.444[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.517.446[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.517.449[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.517.452[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.517.455[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.517.458[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.517.460[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.517.463[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.517.466[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.517.468[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.517.471[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.517.475[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.517.478[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.517.480[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.517.483[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.517.486[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.517.489[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.517.492[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.517.494[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.517.497[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.517.500[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.517.503[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.517.506[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.517.510[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.517.513[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.517.515[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.517.518[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.517.521[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.517.524[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.517.527[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.517.530[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.517.534[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.517.537[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.517.540[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.517.547[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.517.550[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.517.553[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.517.556[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.517.558[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.517.561[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.517.564[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.517.567[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.517.570[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.517.573[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.517.576[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.517.580[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.517.583[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.517.586[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.517.589[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.517.591[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.517.594[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.517.597[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.517.600[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.517.605[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.517.608[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.517.611[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.517.615[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.517.618[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.517.621[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.517.624[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.517.626[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.517.629[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.517.633[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.517.636[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.517.639[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.517.642[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.517.644[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.517.648[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.517.651[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.517.654[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.517.657[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.517.660[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.517.663[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.517.666[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.517.669[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.517.671[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.517.674[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.517.677[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.517.681[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.517.684[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.517.687[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.517.690[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.517.693[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.517.696[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.517.700[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.517.703[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.517.706[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.517.712[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.517.715[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.517.719[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.517.722[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.517.725[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.517.728[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.517.731[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.517.735[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.517.738[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.517.741[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.517.744[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.517.747[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.517.750[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.517.752[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.517.756[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.517.759[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.517.762[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.517.765[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.517.768[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.517.771[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.517.774[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.517.777[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.517.780[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.517.783[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.517.786[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.517.790[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.517.793[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.517.796[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.517.799[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.517.801[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.517.804[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.517.807[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.517.810[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.517.813[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.517.816[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.517.819[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.517.823[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.517.825[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.517.828[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.517.831[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.517.834[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.517.837[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.517.840[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.517.843[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.517.846[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.517.849[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.517.852[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.517.855[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.517.858[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.517.861[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.517.865[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.517.868[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.517.871[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.517.877[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.517.880[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.517.883[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.517.886[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.517.889[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.517.893[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.517.896[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.517.899[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.517.902[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.517.905[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.517.908[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.517.911[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.517.913[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.517.916[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.517.919[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.517.922[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.517.926[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.517.929[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.517.931[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.517.934[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.517.937[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.517.940[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.517.943[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.517.946[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.517.949[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.517.952[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.517.955[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.517.958[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.517.961[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.517.964[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.517.967[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.517.970[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.517.972[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.517.975[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.517.978[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.517.981[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.517.984[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.517.987[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.517.990[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.517.993[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.517.996[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.517.999[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.518.002[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.518.005[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.518.008[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.518.011[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.518.013[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.518.016[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.518.019[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.518.022[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.518.027[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.518.030[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.518.033[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.518.039[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.518.042[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.518.045[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.518.048[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.518.051[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.518.054[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.518.056[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.518.059[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.518.063[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.518.066[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.518.069[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.518.072[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.518.075[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.518.078[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.518.081[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.518.084[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.518.087[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.518.089[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.518.092[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.518.096[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.518.099[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.518.102[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.518.105[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.518.108[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.518.111[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.518.114[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.518.117[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.518.120[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.518.123[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.518.126[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.518.132[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.518.135[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.518.138[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.518.141[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.518.144[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.518.147[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.518.150[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.518.153[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.518.156[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.518.159[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.518.162[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.518.166[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.518.169[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.518.172[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.518.175[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.518.178[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.518.181[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.518.184[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.518.187[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.518.191[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.518.195[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.518.198[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.518.202[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.518.209[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.518.212[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.518.215[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.518.218[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.518.221[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.518.224[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.518.227[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.518.230[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.518.233[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.518.236[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.518.240[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.518.244[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.518.247[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.518.249[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.518.253[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.518.256[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.518.259[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.518.261[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.518.264[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.518.267[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.518.271[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.518.275[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.518.278[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.518.281[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.518.284[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.518.287[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.518.290[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.518.293[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.518.296[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.518.299[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.518.302[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.518.305[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.518.307[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.518.311[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.518.314[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.518.318[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.518.321[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.518.324[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.518.327[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.518.330[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.518.333[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.518.336[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.518.339[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.518.342[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.518.346[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.518.349[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.518.352[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.518.354[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.518.358[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.518.361[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.518.365[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.518.368[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.518.371[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.518.378[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.518.381[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.518.385[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.518.389[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.518.391[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.518.394[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.518.397[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.518.401[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.518.404[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.518.407[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.518.410[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.518.413[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.518.416[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.518.419[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.518.423[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.518.426[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.518.429[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.518.432[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.518.435[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.518.438[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.518.441[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.518.444[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.518.447[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.518.450[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.518.455[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.518.458[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.518.461[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.518.464[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.518.468[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.518.471[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.518.474[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.518.477[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.518.480[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.518.484[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.518.487[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.518.491[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.518.494[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.518.497[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.518.500[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.518.503[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.518.506[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.518.509[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.518.513[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.518.516[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.518.519[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.518.522[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.518.526[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.518.529[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.518.533[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.518.536[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.518.541[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.518.544[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.518.548[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.518.555[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.518.559[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.518.562[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.518.565[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.518.569[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.518.573[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.518.577[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.518.580[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.518.585[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.518.589[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.518.592[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.518.600[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.518.607[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.518.610[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.518.614[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.518.617[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.518.622[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.518.626[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.518.630[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.518.633[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.518.640[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.519.692[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.519.786[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.519.786[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.519.787[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.519.789[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.519.789[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.522.698[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.522.699[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.522.700[0m [32mI [0mllama_context: n_ctx         = 262144
[34m0.00.522.700[0m [32mI [0mllama_context: n_ctx_seq     = 262144
[34m0.00.522.700[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.522.700[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.522.700[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.522.701[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.522.701[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.522.703[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.522.703[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.522.703[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.00.522.706[0m [32mI [0mBuild with Macros:
[34m0.00.522.706[0m [32mI [0m  GGML_SYCL_FORCE_MMQ: no
[34m0.00.522.706[0m [32mI [0m  GGML_SYCL_F16: yes
[34m0.00.522.706[0m [32mI [0m  GGML_SYCL_GRAPH: yes
[34m0.00.522.706[0m [32mI [0m  GGML_SYCL_DNNL: yes
[34m0.00.522.706[0m [32mI [0m  GGML_SYCL_SUPPORT_LEVEL_ZERO: yes
[34m0.00.522.706[0m [32mI [0mRunning with Environment Variables:
[34m0.00.522.706[0m [32mI [0m  GGML_SYCL_DEBUG: 0
[34m0.00.522.706[0m [32mI [0m  GGML_SYCL_DISABLE_OPT: 0
[34m0.00.522.706[0m [32mI [0m  GGML_SYCL_DISABLE_GRAPH: 0
[34m0.00.522.707[0m [32mI [0m  GGML_SYCL_ENABLE_LEVEL_ZERO: 1
[34m0.00.522.707[0m [32mI [0m  GGML_SYCL_DISABLE_DNN: 0
[34m0.00.522.707[0m [32mI [0m  GGML_SYCL_PRIORITIZE_DMMV: 0
[34m0.00.522.707[0m [32mI [0m  GGML_SYCL_USE_ASYNC_MEM_OP: 1
[34m0.00.522.707[0m [32mI [0m  GGML_SYCL_ENABLE_FLASH_ATTN: 1
[34m0.00.522.708[0m [32mI [0mFound 1 SYCL devices:
[34m0.00.522.709[0m [32mI [0m|  |                   |                                       |       |Max    |        |Max  |Global |                     |
[34m0.00.522.709[0m [32mI [0m|  |                   |                                       |       |compute|Max work|sub  |mem    |                     |
[34m0.00.522.709[0m [32mI [0m|ID|        Device Type|                                   Name|Version|units  |group   |group|size   |       Driver version|
[34m0.00.522.709[0m [32mI [0m|--|-------------------|---------------------------------------|-------|-------|--------|-----|-------|---------------------|
[34m0.00.522.824[0m [32mI [0m| 0| [level_zero:gpu:0]|                Intel Graphics [0xe223]|   20.2|    256|    1024|   32| 34242M|         1.15.37833+4|
[34m0.00.522.825[0m [32mI [0mSYCL Optimization Feature:
[34m0.00.522.825[0m [32mI [0m|ID|        Device Type|Reorder|
[34m0.00.522.825[0m [32mI [0m|--|-------------------|-------|
[34m0.00.522.827[0m [32mI [0m| 0| [level_zero:gpu:0]|      Y|
[34m0.00.522.830[0m [32mI [0m[MTP-DIAG] ggml_backend_sycl_init(device=0) - backend #1 created
[34m0.00.522.834[0m [33mD set_abort_callback: call
[0m[34m0.00.522.879[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.525.995[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.525.996[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.525.997[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.525.998[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.526.003[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.526.003[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.526.003[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.526.003[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.526.004[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.526.004[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.526.004[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.526.004[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.526.005[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.526.005[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.526.005[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.526.005[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.526.007[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.526.007[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.526.007[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.526.007[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.526.008[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.526.008[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.526.008[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.526.008[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.526.008[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.526.009[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.526.009[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.526.009[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.526.009[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.526.009[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.526.009[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.526.009[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.526.010[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.526.010[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.526.010[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.526.010[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.526.011[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.526.011[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.526.011[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.526.011[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.526.012[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.526.012[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.526.012[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.526.012[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.526.013[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.526.013[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.526.013[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.526.013[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.526.013[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.526.013[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.526.013[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.526.014[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.526.014[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.526.014[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.526.014[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.526.014[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.526.029[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.526.029[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.526.029[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.526.030[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.526.030[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.526.030[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.526.030[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.526.030[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.526.031[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.526.032[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.526.034[0m [32mI [0mllama_kv_cache: size = 16384.00 MiB (262144 cells,  16 layers,  1/1 seqs), K (f16): 8192.00 MiB, V (f16): 8192.00 MiB
[34m0.00.526.034[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.526.035[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.526.036[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.526.039[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.526.039[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.526.040[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.526.040[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.526.040[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.526.040[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.526.041[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.526.041[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.526.041[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.526.041[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.526.041[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.526.042[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.526.042[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.526.042[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.526.042[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.526.042[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.526.043[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.526.043[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.526.043[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.526.043[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.526.043[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.526.044[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.526.044[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.526.044[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.526.044[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.526.044[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.526.045[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.526.045[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.526.045[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.526.045[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.526.045[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.526.046[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.526.046[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.526.046[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.526.046[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.526.046[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.526.047[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.526.047[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.526.047[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.526.047[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.526.047[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.526.048[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.526.048[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.526.048[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.526.048[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.526.048[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.526.049[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.526.049[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.526.049[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.526.049[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.526.049[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.526.050[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.526.050[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.526.050[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.526.050[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.526.050[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.526.051[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.526.051[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.526.051[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.526.051[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.526.051[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.526.052[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.526.052[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.526.052[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.541.955[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   149.62 MiB
[34m0.00.541.963[0m [32mI [0mllama_memory_recurrent: size =  149.62 MiB (     1 cells,  65 layers,  1 seqs  0 rs_seq), R (f32):    5.62 MiB, S (f32):  144.00 MiB
[34m0.00.541.964[0m [33mD llama_context: enumerating backends
[0m[34m0.00.541.968[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.541.970[0m [32mI [0msched_reserve: reserving ...
[34m0.00.541.973[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.550.939[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.550.946[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.550.947[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.551.715[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.551.716[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.551.717[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.552.306[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.552.307[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.552.858[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.552.859[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.553.208[0m [32mI [0m[MTP-DIAG] SYCL default_queue(device=0,stream=0) addr=0x3bbb8198
[34m0.00.553.776[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.554.297[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.554.815[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   824.02 MiB
[34m0.00.554.816[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.00.554.816[0m [32mI [0msched_reserve: graph nodes  = 3704
[34m0.00.554.816[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.554.818[0m [32mI [0msched_reserve: reserve took 12.85 ms, sched copies = 1
[34m0.00.554.996[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.554.997[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 32358 + (33744 = 16386 +   16533 +     824) +      -33447 |
[34m0.00.554.997[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                   1214 =   682 +       0 +     532                |
[34m0.00.578.967[0m [32mI [0mcommon_params_fit_impl: projected to use 33744 MiB of device memory vs. 32358 MiB of free device memory
[34m0.00.578.969[0m [32mI [0mcommon_params_fit_impl: cannot meet free memory target of 1024 MiB, need to reduce device memory by 2410 MiB
[34m0.00.609.513[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.609.533[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.609.535[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.609.536[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.609.536[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.609.540[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.609.540[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.609.541[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.609.541[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.609.541[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.609.541[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.609.542[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.609.543[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.609.543[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.609.543[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.609.544[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.609.544[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.609.544[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.609.549[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.609.549[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.609.549[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.609.550[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.609.550[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.609.550[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.609.550[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.609.551[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.609.553[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.609.553[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.609.554[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.609.554[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.609.554[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.609.554[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.609.554[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.609.555[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.609.555[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.609.555[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.609.555[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.609.555[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.609.556[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.609.556[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.626.126[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.630.668[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.647.129[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.647.131[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.647.132[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.647.132[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.647.133[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.647.134[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.647.135[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.647.135[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.647.136[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.647.136[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.647.136[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.647.137[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.647.137[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.647.138[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.647.138[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.647.138[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.647.138[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.647.139[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.647.140[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.647.142[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.647.202[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32358 MiB free
[34m0.00.709.983[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.722.381[0m [32mI [0mload: 0 unused tokens
[34m0.00.722.390[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.722.390[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.722.390[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.722.390[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.722.391[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.722.391[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.722.392[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.722.392[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.722.392[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.722.392[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.722.639[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.723.837[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.723.908[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.724.089[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.726.194[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.726.537[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.729.701[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.734.063[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.735.257[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.736.177[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.736.887[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.737.762[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.745.895[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.745.896[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.745.897[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.745.897[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.745.897[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.745.897[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.746.273[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.792.859[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.792.866[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.792.866[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.792.866[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.792.866[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.792.866[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.792.867[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.792.867[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.792.869[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.792.870[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.792.870[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.792.871[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.792.871[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.792.871[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.792.871[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.792.872[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.792.872[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.792.873[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.792.873[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.792.874[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.792.875[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.792.875[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.792.875[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.792.875[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.792.875[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.792.876[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.792.876[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.792.876[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.792.876[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.792.876[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.792.877[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.792.877[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.792.877[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.792.877[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.792.877[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.792.878[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.792.878[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.792.878[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.792.878[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.792.879[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.792.879[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.792.879[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.792.879[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.792.879[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.792.879[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.792.879[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.792.879[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.792.880[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.792.880[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.792.881[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.792.881[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.792.881[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.792.881[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.792.881[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.792.881[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.792.881[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.792.881[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.792.882[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.792.882[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.792.882[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.792.882[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.792.882[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.792.882[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.792.882[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.792.882[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.792.882[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.792.882[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.792.883[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.792.883[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.792.883[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.792.930[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.930[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.930[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.930[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.930[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.930[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.930[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.930[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.931[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.931[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.931[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.931[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.931[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.931[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.931[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.931[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.931[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.932[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.932[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.932[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.932[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.932[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.932[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.932[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.932[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.932[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.933[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.933[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.933[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.933[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.933[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.933[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.933[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.933[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.933[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.934[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.935[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.935[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.945[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.946[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.946[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.946[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.946[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.946[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.946[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.946[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.946[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.947[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.947[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.947[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.947[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.947[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.947[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.947[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.947[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.947[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.792.948[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.793.005[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.793.011[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.793.015[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.793.018[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.793.021[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.793.024[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.793.027[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.793.030[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.793.033[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.793.036[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.793.039[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.793.041[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.793.044[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.793.047[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.793.052[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.793.055[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.793.074[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.793.077[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.793.080[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.793.083[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.793.085[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.793.088[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.793.091[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.793.093[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.793.096[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.793.099[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.793.102[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.793.104[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.793.107[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.793.109[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.793.111[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.793.114[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.793.117[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.793.119[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.793.122[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.793.125[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.793.128[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.793.131[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.793.133[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.793.136[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.793.138[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.793.141[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.793.143[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.793.146[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.793.148[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.793.151[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.793.154[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.793.159[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.793.162[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.793.164[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.793.169[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.793.172[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.793.175[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.793.177[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.793.180[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.793.182[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.793.185[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.793.187[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.793.190[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.793.193[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.793.196[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.793.198[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.793.201[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.793.203[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.793.206[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.793.208[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.793.211[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.793.213[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.793.215[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.793.218[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.793.221[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.793.224[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.793.226[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.793.229[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.793.231[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.793.234[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.793.236[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.793.239[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.793.241[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.793.244[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.793.247[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.793.249[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.793.252[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.793.254[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.793.257[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.793.260[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.793.262[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.793.265[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.793.267[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.793.270[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.793.272[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.793.275[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.793.278[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.793.280[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.793.282[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.793.285[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.793.287[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.793.289[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.793.292[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.793.294[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.793.298[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.793.300[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.793.302[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.793.309[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.793.311[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.793.314[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.793.316[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.793.319[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.793.321[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.793.323[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.793.326[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.793.328[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.793.331[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.793.333[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.793.337[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.793.340[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.793.342[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.793.344[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.793.347[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.793.349[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.793.351[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.793.354[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.793.356[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.793.358[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.793.361[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.793.364[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.793.367[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.793.370[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.793.372[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.793.374[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.793.377[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.793.379[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.793.382[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.793.384[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.793.386[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.793.389[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.793.393[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.793.396[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.793.399[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.793.402[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.793.404[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.793.407[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.793.410[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.793.413[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.793.415[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.793.418[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.793.420[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.793.424[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.793.427[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.793.429[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.793.432[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.793.435[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.793.438[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.793.441[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.793.444[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.793.447[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.793.452[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.793.455[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.793.458[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.793.461[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.793.463[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.793.466[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.793.469[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.793.471[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.793.474[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.793.477[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.793.479[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.793.482[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.793.485[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.793.488[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.793.491[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.793.494[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.793.496[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.793.499[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.793.501[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.793.504[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.793.507[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.793.509[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.793.512[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.793.515[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.793.518[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.793.521[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.793.523[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.793.526[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.793.529[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.793.531[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.793.534[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.793.536[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.793.539[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.793.541[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.793.544[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.793.547[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.793.550[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.793.553[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.793.556[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.793.559[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.793.561[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.793.564[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.793.566[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.793.569[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.793.572[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.793.574[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.793.577[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.793.580[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.793.583[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.793.586[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.793.589[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.793.592[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.793.594[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.793.600[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.793.607[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.793.610[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.793.613[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.793.616[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.793.619[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.793.622[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.793.625[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.793.627[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.793.630[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.793.632[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.793.635[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.793.638[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.793.640[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.793.643[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.793.645[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.793.650[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.793.652[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.793.655[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.793.657[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.793.660[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.793.662[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.793.665[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.793.667[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.793.670[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.793.672[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.793.675[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.793.678[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.793.681[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.793.683[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.793.686[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.793.688[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.793.690[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.793.693[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.793.695[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.793.698[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.793.700[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.793.703[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.793.706[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.793.709[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.793.711[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.793.714[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.793.716[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.793.719[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.793.721[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.793.724[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.793.726[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.793.728[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.793.731[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.793.734[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.793.738[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.793.740[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.793.743[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.793.748[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.793.751[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.793.754[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.793.756[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.793.759[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.793.761[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.793.764[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.793.768[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.793.771[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.793.774[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.793.776[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.793.779[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.793.781[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.793.784[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.793.786[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.793.789[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.793.791[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.793.794[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.793.796[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.793.800[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.793.802[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.793.805[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.793.808[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.793.811[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.793.813[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.793.816[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.793.818[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.793.821[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.793.824[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.793.826[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.793.830[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.793.832[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.793.835[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.793.837[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.793.840[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.793.843[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.793.845[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.793.848[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.793.851[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.793.854[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.793.857[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.793.860[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.793.863[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.793.865[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.793.868[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.793.870[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.793.872[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.793.875[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.793.877[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.793.880[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.793.884[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.793.886[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.793.890[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.793.895[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.793.898[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.793.901[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.793.903[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.793.906[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.793.908[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.793.911[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.793.913[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.793.916[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.793.918[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.793.922[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.793.925[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.793.927[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.793.930[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.793.932[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.793.935[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.793.937[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.793.939[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.793.942[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.793.944[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.793.947[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.793.951[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.793.953[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.793.956[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.793.958[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.793.961[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.793.963[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.793.966[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.793.968[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.793.971[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.793.973[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.793.976[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.793.979[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.793.982[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.793.985[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.793.987[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.793.990[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.793.992[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.793.995[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.793.998[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.794.000[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.794.003[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.794.005[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.794.008[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.794.011[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.794.014[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.794.016[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.794.019[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.794.022[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.794.024[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.794.028[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.794.030[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.794.033[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.794.038[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.794.041[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.794.045[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.794.047[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.794.050[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.794.052[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.794.055[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.794.058[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.794.060[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.794.063[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.794.066[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.794.069[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.794.072[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.794.075[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.794.077[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.794.080[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.794.083[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.794.085[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.794.114[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.794.117[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.794.120[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.794.123[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.794.125[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.794.128[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.794.132[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.794.135[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.794.137[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.794.140[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.794.143[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.794.145[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.794.148[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.794.151[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.794.153[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.794.156[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.794.159[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.794.163[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.794.166[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.794.168[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.794.171[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.794.174[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.794.177[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.794.180[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.794.182[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.794.185[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.794.188[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.794.191[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.794.194[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.794.197[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.794.200[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.794.203[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.794.207[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.794.210[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.794.213[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.794.219[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.794.222[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.794.225[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.794.228[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.794.232[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.794.234[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.794.237[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.794.240[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.794.243[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.794.246[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.794.249[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.794.251[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.794.254[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.794.257[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.794.260[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.794.263[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.794.266[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.794.269[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.794.271[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.794.274[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.794.277[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.794.280[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.794.283[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.794.285[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.794.288[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.794.291[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.794.294[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.794.297[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.794.300[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.794.303[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.794.306[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.794.308[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.794.311[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.794.314[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.794.317[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.794.320[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.794.322[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.794.325[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.794.329[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.794.332[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.794.335[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.794.337[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.794.340[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.794.343[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.794.345[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.794.348[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.794.351[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.794.354[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.794.356[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.794.360[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.794.364[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.794.367[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.794.370[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.794.376[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.794.379[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.794.381[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.794.384[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.794.387[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.794.390[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.794.393[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.794.396[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.794.399[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.794.402[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.794.405[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.794.408[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.794.410[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.794.413[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.794.416[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.794.419[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.794.421[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.794.424[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.794.428[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.794.431[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.794.433[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.794.436[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.794.439[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.794.442[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.794.445[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.794.448[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.794.450[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.794.453[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.794.456[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.794.460[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.794.462[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.794.465[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.794.468[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.794.471[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.794.473[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.794.477[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.794.480[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.794.482[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.794.485[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.794.488[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.794.492[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.794.495[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.794.498[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.794.501[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.794.504[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.794.507[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.794.510[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.794.512[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.794.515[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.794.518[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.794.522[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.794.525[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.794.529[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.794.536[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.794.538[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.794.541[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.794.544[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.794.547[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.794.550[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.794.553[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.794.556[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.794.559[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.794.562[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.794.566[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.794.569[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.794.572[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.794.575[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.794.578[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.794.581[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.794.583[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.794.586[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.794.589[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.794.592[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.794.595[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.794.599[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.794.604[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.794.607[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.794.610[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.794.613[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.794.616[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.794.619[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.794.622[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.794.625[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.794.628[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.794.631[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.794.634[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.794.637[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.794.640[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.794.643[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.794.646[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.794.649[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.794.652[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.794.655[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.794.658[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.794.661[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.794.664[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.794.667[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.794.670[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.794.673[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.794.676[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.794.682[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.794.686[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.794.689[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.794.693[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.794.696[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.794.699[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.794.706[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.794.711[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.794.714[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.794.717[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.794.720[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.794.723[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.794.726[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.794.729[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.794.732[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.794.735[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.794.738[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.794.741[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.794.744[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.794.747[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.794.750[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.794.753[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.794.756[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.794.759[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.794.762[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.794.765[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.794.768[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.794.771[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.794.774[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.794.778[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.794.781[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.794.784[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.794.787[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.794.789[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.794.792[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.794.795[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.794.798[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.794.801[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.794.804[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.794.807[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.794.810[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.794.814[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.794.817[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.794.820[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.794.823[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.794.826[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.794.829[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.794.831[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.794.834[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.794.837[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.794.840[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.794.843[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.794.847[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.794.849[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.794.852[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.794.855[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.794.859[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.794.862[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.794.865[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.794.871[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.794.874[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.794.877[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.794.880[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.794.884[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.794.887[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.794.890[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.794.893[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.794.896[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.794.899[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.794.902[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.794.904[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.794.907[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.794.910[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.794.913[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.794.917[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.794.920[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.794.923[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.794.926[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.794.928[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.794.931[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.794.934[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.794.937[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.794.940[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.794.943[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.794.946[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.794.950[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.794.953[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.794.956[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.794.959[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.794.961[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.794.964[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.794.967[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.794.970[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.794.973[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.794.976[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.794.979[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.794.983[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.794.986[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.794.989[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.794.991[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.794.997[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.795.000[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.795.003[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.795.006[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.795.009[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.795.012[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.795.015[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.795.018[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.795.021[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.795.026[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.795.029[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.795.032[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.795.038[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.795.041[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.795.044[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.795.047[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.795.050[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.795.053[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.795.057[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.795.060[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.795.063[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.795.066[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.795.069[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.795.072[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.795.075[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.795.077[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.795.080[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.795.084[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.795.087[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.795.090[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.795.093[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.795.096[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.795.099[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.795.103[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.795.106[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.795.109[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.795.112[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.795.115[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.795.118[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.795.121[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.795.125[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.795.129[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.795.132[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.795.135[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.795.138[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.795.141[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.795.144[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.795.147[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.795.150[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.795.153[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.795.157[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.795.160[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.795.164[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.795.167[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.795.170[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.795.173[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.795.176[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.795.179[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.795.182[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.795.185[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.795.189[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.795.192[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.795.196[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.795.200[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.795.203[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.795.210[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.795.213[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.795.216[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.795.219[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.795.223[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.795.226[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.795.229[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.795.232[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.795.235[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.795.239[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.795.242[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.795.245[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.795.248[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.795.251[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.795.254[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.795.257[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.795.260[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.795.263[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.795.266[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.795.269[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.795.273[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.795.277[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.795.280[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.795.283[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.795.286[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.795.289[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.795.292[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.795.295[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.795.299[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.795.302[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.795.305[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.795.309[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.795.312[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.795.315[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.795.318[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.795.321[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.795.324[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.795.327[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.795.330[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.795.333[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.795.336[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.795.339[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.795.342[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.795.346[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.795.349[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.795.352[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.795.355[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.795.358[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.795.362[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.795.365[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.795.369[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.795.372[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.795.375[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.795.382[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.795.386[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.795.389[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.795.392[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.795.395[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.795.398[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.795.401[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.795.405[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.795.408[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.795.411[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.795.414[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.795.417[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.795.421[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.795.424[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.795.427[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.795.430[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.795.433[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.795.436[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.795.439[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.795.442[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.795.445[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.795.449[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.795.452[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.795.456[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.795.459[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.795.463[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.795.466[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.795.469[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.795.472[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.795.476[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.795.479[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.795.482[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.795.485[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.795.488[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.795.492[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.795.496[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.795.499[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.795.502[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.795.506[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.795.509[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.795.512[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.795.515[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.795.519[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.795.522[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.795.576[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.795.580[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.795.583[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.795.586[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.795.590[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.795.593[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.795.599[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.795.605[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.795.609[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.795.616[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.795.620[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.795.623[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.795.638[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.795.641[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.795.644[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.795.648[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.795.652[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.795.657[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.795.661[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.795.664[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.795.672[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.795.676[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.795.679[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.795.684[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.795.687[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.795.691[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.795.695[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.795.699[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.795.703[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.795.710[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.796.775[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.796.849[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.796.849[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.796.850[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.796.851[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.796.851[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.799.447[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.799.448[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.799.448[0m [32mI [0mllama_context: n_ctx         = 4096
[34m0.00.799.449[0m [32mI [0mllama_context: n_ctx_seq     = 4096
[34m0.00.799.449[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.799.449[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.799.449[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.799.449[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.799.449[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.799.450[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.799.450[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.799.451[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.00.799.451[0m [35mW llama_context: n_ctx_seq (4096) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.00.799.452[0m [32mI [0m[MTP-DIAG] ggml_backend_sycl_init(device=0) - backend #2 created
[34m0.00.799.456[0m [33mD set_abort_callback: call
[0m[34m0.00.799.522[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.799.543[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.799.544[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.799.544[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.799.544[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.799.547[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.799.547[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.799.547[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.799.547[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.799.548[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.799.548[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.799.548[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.799.548[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.799.549[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.799.549[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.799.549[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.799.549[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.799.550[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.799.550[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.799.550[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.799.550[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.799.551[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.799.551[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.799.551[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.799.551[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.799.551[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.799.551[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.799.551[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.799.561[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.799.562[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.799.562[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.799.563[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.799.563[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.799.563[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.799.563[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.799.563[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.799.564[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.799.565[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.799.565[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.799.565[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.799.565[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.799.565[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.799.565[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.799.566[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.799.566[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.799.566[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.799.566[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.799.566[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.799.566[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.799.567[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.799.567[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.799.567[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.799.567[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.799.567[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.799.568[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.799.568[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.799.568[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.799.569[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.799.569[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.799.569[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.799.569[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.799.570[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.799.570[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.799.570[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.799.570[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.799.571[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.799.571[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.799.573[0m [32mI [0mllama_kv_cache: size =  256.00 MiB (  4096 cells,  16 layers,  1/1 seqs), K (f16):  128.00 MiB, V (f16):  128.00 MiB
[34m0.00.799.574[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.799.574[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.799.575[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.799.576[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.799.577[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.799.577[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.799.577[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.799.577[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.799.578[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.799.578[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.799.578[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.799.578[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.799.578[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.799.579[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.799.579[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.799.579[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.799.579[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.799.579[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.799.579[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.799.580[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.799.580[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.799.580[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.799.580[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.799.580[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.799.581[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.799.581[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.799.581[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.799.581[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.799.582[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.799.582[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.799.582[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.799.582[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.799.582[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.799.583[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.799.583[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.799.583[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.799.583[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.799.583[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.799.583[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.799.584[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.799.584[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.799.584[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.799.584[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.799.584[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.799.585[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.799.585[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.799.585[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.799.585[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.799.585[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.799.586[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.799.586[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.799.586[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.799.586[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.799.587[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.799.587[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.799.587[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.799.587[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.799.587[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.799.587[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.799.588[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.799.588[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.799.588[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.799.588[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.799.588[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.799.588[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.799.589[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.799.589[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.800.734[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   149.62 MiB
[34m0.00.800.737[0m [32mI [0mllama_memory_recurrent: size =  149.62 MiB (     1 cells,  65 layers,  1 seqs  0 rs_seq), R (f32):    5.62 MiB, S (f32):  144.00 MiB
[34m0.00.800.737[0m [33mD llama_context: enumerating backends
[0m[34m0.00.800.738[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.800.738[0m [32mI [0msched_reserve: reserving ...
[34m0.00.800.738[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.807.038[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.807.041[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.807.042[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.807.651[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.807.652[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.807.652[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.808.212[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.808.213[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.808.776[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.808.777[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.809.964[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.810.502[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.811.044[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   513.02 MiB
[34m0.00.811.046[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =    28.02 MiB
[34m0.00.811.046[0m [32mI [0msched_reserve: graph nodes  = 3704
[34m0.00.811.046[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.811.047[0m [32mI [0msched_reserve: reserve took 10.31 ms, sched copies = 1
[34m0.00.811.193[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.811.194[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 32358 + (17305 = 16386 +     405 +     513) +      -17008 |
[34m0.00.811.194[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                    710 =   682 +       0 +      28                |
[34m0.00.834.906[0m [32mI [0mcommon_params_fit_impl: context size reduced from 262144 to 224256 -> need 2413 MiB less memory in total
[34m0.00.834.908[0m [32mI [0mcommon_params_fit_impl: entire model can be fit by reducing context
[34m0.00.834.909[0m [32mI [0mcommon_fit_params: successfully fit params to free device memory
[34m0.00.834.911[0m [32mI [0mcommon_fit_params: fitting params to free memory took 0.56 seconds
[34m0.00.865.362[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.865.380[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.865.382[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.865.383[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.865.384[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.865.385[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.865.386[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.865.386[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.865.386[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.865.387[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.865.387[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.865.387[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.865.388[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.865.388[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.865.389[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.865.389[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.865.389[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.865.390[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.865.394[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.865.395[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.865.395[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.865.395[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.865.395[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.865.396[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.865.396[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.865.397[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.865.398[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.865.398[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.865.399[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.865.399[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.865.399[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.865.399[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.865.400[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.865.400[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.865.400[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.865.400[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.865.401[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.865.401[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.865.401[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.865.401[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.882.006[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.886.445[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.902.678[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.902.679[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.902.680[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.902.680[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.902.680[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.902.682[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.902.682[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.902.682[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.902.683[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.902.683[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.902.683[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.902.684[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.902.684[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.902.685[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.902.685[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.902.685[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.902.685[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.902.686[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.902.687[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.902.688[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.902.742[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32358 MiB free
[34m0.00.963.735[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.976.132[0m [32mI [0mload: 0 unused tokens
[34m0.00.976.140[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.976.140[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.976.140[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.976.140[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.976.141[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.976.141[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.976.141[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.976.141[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.976.142[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.976.142[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.976.382[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.977.577[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.977.648[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.977.821[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.979.984[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.980.295[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.983.398[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.987.664[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.988.825[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.989.710[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.990.377[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.991.260[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.999.528[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.999.529[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.999.530[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.999.530[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.999.530[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.999.530[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.999.885[0m [32mI [0mload: special tokens cache size = 33
[34m0.01.048.791[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.01.048.797[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.01.048.798[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.01.048.798[0m [32mI [0mprint_info: no_alloc              = 0
[34m0.01.048.798[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.01.048.798[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.01.048.798[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.01.048.798[0m [32mI [0mprint_info: n_layer               = 65
[34m0.01.048.801[0m [32mI [0mprint_info: n_head                = 24
[34m0.01.048.802[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.01.048.802[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.01.048.802[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.01.048.802[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.01.048.803[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.01.048.803[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.01.048.803[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.01.048.804[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.01.048.805[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.01.048.805[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.01.048.806[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.01.048.806[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.01.048.806[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.01.048.806[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.01.048.806[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.01.048.807[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.01.048.807[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.01.048.807[0m [32mI [0mprint_info: n_expert              = 0
[34m0.01.048.807[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.01.048.808[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.01.048.808[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.01.048.808[0m [32mI [0mprint_info: causal attn           = 1
[34m0.01.048.808[0m [32mI [0mprint_info: pooling type          = -1
[34m0.01.048.808[0m [32mI [0mprint_info: rope type             = 40
[34m0.01.048.808[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.01.048.809[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.01.048.809[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.01.048.809[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.01.048.809[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.01.048.810[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.01.048.810[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.01.048.810[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.01.048.810[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.01.048.810[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.01.048.810[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.01.048.810[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.01.048.810[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.01.048.811[0m [32mI [0mprint_info: model type            = 27B
[34m0.01.048.811[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.01.048.811[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.01.048.812[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.01.048.812[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.01.048.812[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.01.048.812[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.01.048.812[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.01.048.812[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.01.048.813[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.01.048.813[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.01.048.813[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.01.048.813[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.01.048.813[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.01.048.813[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.01.048.813[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.01.048.814[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.01.048.814[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.01.048.814[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.01.048.814[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.01.048.814[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.01.048.814[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.01.048.814[0m [32mI [0mprint_info: max token length      = 256
[34m0.01.048.815[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = true, direct_io = false)
[34m0.01.048.856[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.857[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.857[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.857[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.857[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.857[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.857[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.857[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.857[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.858[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.858[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.858[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.858[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.858[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.858[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.858[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.858[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.858[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.859[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.859[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.859[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.859[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.859[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.859[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.859[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.859[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.859[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.860[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.860[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.860[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.860[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.860[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.860[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.860[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.860[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.860[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.861[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.861[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.861[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.861[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.861[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.861[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.861[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.861[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.861[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.862[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.863[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.863[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.863[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.863[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.863[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.863[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.863[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.863[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.863[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.864[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.864[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.048.880[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.01.048.885[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.01.048.887[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.01.048.890[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.01.048.894[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.01.048.896[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.01.048.912[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.01.048.915[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.01.048.918[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.01.048.921[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.01.048.924[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.01.048.926[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.01.048.929[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.01.048.931[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.01.048.934[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.01.048.936[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.01.048.939[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.01.048.942[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.01.048.945[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.01.048.947[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.01.048.950[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.01.048.953[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.01.048.955[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.01.048.957[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.01.048.960[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.01.048.962[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.01.048.965[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.01.048.967[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.01.048.969[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.01.048.972[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.01.048.974[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.01.048.977[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.01.048.980[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.01.048.982[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.01.048.986[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.01.048.997[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.01.049.000[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.01.049.003[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.01.049.005[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.01.049.008[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.01.049.010[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.01.049.013[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.01.049.015[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.01.049.018[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.01.049.020[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.01.049.023[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.01.049.026[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.01.049.030[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.01.049.033[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.01.049.035[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.01.049.041[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.01.049.043[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.01.049.046[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.01.049.049[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.01.049.051[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.01.049.054[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.01.049.056[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.01.049.059[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.01.049.062[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.01.049.064[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.01.049.067[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.01.049.070[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.01.049.072[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.01.049.075[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.01.049.077[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.01.049.080[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.01.049.082[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.01.049.085[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.01.049.087[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.01.049.090[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.01.049.092[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.01.049.095[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.01.049.098[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.01.049.100[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.01.049.107[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.01.049.110[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.01.049.112[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.01.049.115[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.01.049.118[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.01.049.120[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.01.049.124[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.01.049.127[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.01.049.136[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.01.049.139[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.01.049.141[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.01.049.144[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.01.049.147[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.01.049.149[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.01.049.152[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.01.049.154[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.01.049.157[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.01.049.159[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.01.049.162[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.01.049.165[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.01.049.167[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.01.049.170[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.01.049.173[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.01.049.176[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.01.049.178[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.01.049.181[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.01.049.185[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.01.049.187[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.01.049.190[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.01.049.196[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.01.049.198[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.01.049.201[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.01.049.203[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.01.049.206[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.01.049.208[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.01.049.211[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.01.049.213[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.01.049.218[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.01.049.221[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.01.049.224[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.01.049.227[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.01.049.229[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.01.049.231[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.01.049.235[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.01.049.238[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.01.049.247[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.01.049.250[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.01.049.252[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.01.049.254[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.01.049.257[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.01.049.260[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.01.049.263[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.01.049.265[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.01.049.268[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.01.049.270[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.01.049.273[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.01.049.276[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.01.049.278[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.01.049.281[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.01.049.284[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.01.049.286[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.01.049.289[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.01.049.291[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.01.049.294[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.01.049.297[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.01.049.300[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.01.049.303[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.01.049.306[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.01.049.309[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.01.049.311[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.01.049.314[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.01.049.317[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.01.049.321[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.01.049.323[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.01.049.326[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.01.049.328[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.01.049.331[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.01.049.336[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.01.049.347[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.01.049.351[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.01.049.354[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.01.049.356[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.01.049.362[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.01.049.365[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.01.049.367[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.01.049.370[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.01.049.373[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.01.049.376[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.01.049.379[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.01.049.382[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.01.049.384[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.01.049.387[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.01.049.390[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.01.049.392[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.01.049.395[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.01.049.398[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.01.049.400[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.01.049.403[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.01.049.405[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.01.049.408[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.01.049.411[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.01.049.413[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.01.049.416[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.01.049.419[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.01.049.421[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.01.049.424[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.01.049.427[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.01.049.429[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.01.049.432[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.01.049.434[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.01.049.437[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.01.049.440[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.01.049.442[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.01.049.445[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.01.049.447[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.01.049.450[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.01.049.452[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.01.049.455[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.01.049.458[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.01.049.461[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.01.049.463[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.01.049.466[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.01.049.469[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.01.049.471[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.01.049.474[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.01.049.476[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.01.049.479[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.01.049.481[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.01.049.484[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.01.049.486[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.01.049.489[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.01.049.492[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.01.049.496[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.01.049.499[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.01.049.502[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.01.049.507[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.01.049.510[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.01.049.513[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.01.049.515[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.01.049.518[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.01.049.520[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.01.049.523[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.01.049.526[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.01.049.528[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.01.049.531[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.01.049.534[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.01.049.536[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.01.049.539[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.01.049.541[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.01.049.544[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.01.049.547[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.01.049.549[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.01.049.552[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.01.049.554[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.01.049.557[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.01.049.560[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.01.049.562[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.01.049.565[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.01.049.568[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.01.049.570[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.01.049.573[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.01.049.575[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.01.049.578[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.01.049.581[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.01.049.583[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.01.049.586[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.01.049.588[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.01.049.591[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.01.049.593[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.01.049.596[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.01.049.599[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.01.049.604[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.01.049.607[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.01.049.609[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.01.049.612[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.01.049.614[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.01.049.617[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.01.049.620[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.01.049.622[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.01.049.625[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.01.049.627[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.01.049.630[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.01.049.632[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.01.049.635[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.01.049.638[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.01.049.641[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.01.049.644[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.01.049.647[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.01.049.652[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.01.049.671[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.01.049.674[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.01.049.677[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.01.049.679[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.01.049.682[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.01.049.684[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.01.049.687[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.01.049.689[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.01.049.692[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.01.049.695[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.01.049.697[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.01.049.700[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.01.049.703[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.01.049.705[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.01.049.708[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.01.049.710[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.01.049.713[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.01.049.715[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.01.049.718[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.01.049.720[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.01.049.723[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.01.049.726[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.01.049.729[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.01.049.731[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.01.049.734[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.01.049.736[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.01.049.739[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.01.049.741[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.01.049.744[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.01.049.746[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.01.049.749[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.01.049.752[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.01.049.754[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.01.049.757[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.01.049.759[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.01.049.762[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.01.049.764[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.01.049.767[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.01.049.770[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.01.049.772[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.01.049.775[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.01.049.778[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.01.049.780[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.01.049.783[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.01.049.785[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.01.049.788[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.01.049.790[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.01.049.793[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.01.049.796[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.01.049.799[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.01.049.802[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.01.049.804[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.01.049.810[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.01.049.813[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.01.049.816[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.01.049.818[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.01.049.821[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.01.049.823[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.01.049.826[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.01.049.828[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.01.049.831[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.01.049.833[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.01.049.836[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.01.049.838[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.01.049.841[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.01.049.843[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.01.049.846[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.01.049.848[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.01.049.851[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.01.049.853[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.01.049.856[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.01.049.858[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.01.049.861[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.01.049.864[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.01.049.866[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.01.049.869[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.01.049.871[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.01.049.874[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.01.049.877[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.01.049.879[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.01.049.882[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.01.049.884[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.01.049.887[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.01.049.889[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.01.049.892[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.01.049.894[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.01.049.897[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.01.049.900[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.01.049.902[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.01.049.905[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.01.049.907[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.01.049.910[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.01.049.913[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.01.049.915[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.01.049.918[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.01.049.920[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.01.049.923[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.01.049.925[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.01.049.928[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.01.049.930[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.01.049.933[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.01.049.936[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.01.049.940[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.01.049.942[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.01.049.945[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.01.049.951[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.01.049.953[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.01.049.956[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.01.049.958[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.01.049.961[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.01.049.963[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.01.049.966[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.01.049.969[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.01.049.971[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.01.049.974[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.01.049.977[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.01.049.979[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.01.049.982[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.01.049.985[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.01.049.987[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.01.049.990[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.01.049.992[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.01.049.995[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.01.049.997[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.01.050.000[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.01.050.003[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.01.050.006[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.01.050.008[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.01.050.011[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.01.050.014[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.01.050.016[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.01.050.019[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.01.050.022[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.01.050.025[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.01.050.027[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.01.050.030[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.01.050.033[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.01.050.035[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.01.050.038[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.01.050.041[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.01.050.044[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.01.050.046[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.01.050.049[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.01.050.052[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.01.050.055[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.01.050.057[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.01.050.060[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.01.050.063[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.01.050.065[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.01.050.068[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.01.050.070[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.01.050.073[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.01.050.076[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.01.050.078[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.01.050.081[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.01.050.085[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.01.050.088[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.01.050.090[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.01.050.096[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.01.050.099[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.01.050.102[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.01.050.104[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.01.050.107[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.01.050.110[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.01.050.112[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.01.050.115[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.01.050.118[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.01.050.121[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.01.050.123[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.01.050.126[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.01.050.129[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.01.050.131[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.01.050.134[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.01.050.137[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.01.050.140[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.01.050.142[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.01.050.145[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.01.050.147[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.01.050.150[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.01.050.153[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.01.050.156[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.01.050.158[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.01.050.161[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.01.050.164[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.01.050.167[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.01.050.170[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.01.050.173[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.01.050.176[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.01.050.178[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.01.050.181[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.01.050.184[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.01.050.186[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.01.050.189[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.01.050.192[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.01.050.194[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.01.050.197[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.01.050.200[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.01.050.203[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.01.050.205[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.01.050.208[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.01.050.211[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.01.050.213[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.01.050.216[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.01.050.219[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.01.050.221[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.01.050.224[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.01.050.227[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.01.050.230[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.01.050.234[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.01.050.236[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.01.050.239[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.01.050.245[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.01.050.248[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.01.050.250[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.01.050.253[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.01.050.256[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.01.050.258[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.01.050.261[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.01.050.264[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.01.050.267[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.01.050.270[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.01.050.273[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.01.050.276[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.01.050.278[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.01.050.281[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.01.050.283[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.01.050.286[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.01.050.289[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.01.050.292[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.01.050.294[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.01.050.297[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.01.050.300[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.01.050.303[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.01.050.306[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.01.050.308[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.01.050.311[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.01.050.314[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.01.050.316[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.01.050.319[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.01.050.322[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.01.050.325[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.01.050.328[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.01.050.330[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.01.050.333[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.01.050.336[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.01.050.338[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.01.050.342[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.01.050.344[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.01.050.347[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.01.050.350[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.01.050.353[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.01.050.356[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.01.050.358[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.01.050.361[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.01.050.364[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.01.050.367[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.01.050.370[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.01.050.373[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.01.050.376[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.01.050.379[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.01.050.381[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.01.050.385[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.01.050.388[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.01.050.391[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.01.050.397[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.01.050.402[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.01.050.405[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.01.050.408[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.01.050.410[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.01.050.413[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.01.050.416[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.01.050.419[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.01.050.422[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.01.050.425[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.01.050.428[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.01.050.431[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.01.050.434[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.01.050.436[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.01.050.439[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.01.050.442[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.01.050.445[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.01.050.448[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.01.050.451[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.01.050.453[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.01.050.456[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.01.050.459[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.01.050.462[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.01.050.465[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.01.050.468[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.01.050.471[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.01.050.473[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.01.050.476[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.01.050.479[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.01.050.482[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.01.050.485[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.01.050.487[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.01.050.490[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.01.050.493[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.01.050.496[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.01.050.499[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.01.050.502[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.01.050.505[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.01.050.507[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.01.050.510[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.01.050.513[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.01.050.516[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.01.050.519[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.01.050.522[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.01.050.525[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.01.050.527[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.01.050.530[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.01.050.533[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.01.050.536[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.01.050.539[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.01.050.543[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.01.050.546[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.01.050.549[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.01.050.555[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.01.050.558[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.01.050.561[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.01.050.563[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.01.050.566[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.01.050.569[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.01.050.572[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.01.050.575[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.01.050.578[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.01.050.581[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.01.050.584[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.01.050.587[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.01.050.590[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.01.050.593[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.01.050.596[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.01.050.599[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.01.050.604[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.01.050.607[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.01.050.610[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.01.050.613[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.01.050.616[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.01.050.619[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.01.050.622[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.01.050.625[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.01.050.628[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.01.050.631[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.01.050.634[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.01.050.637[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.01.050.640[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.01.050.643[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.01.050.646[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.01.050.649[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.01.050.652[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.01.050.655[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.01.050.658[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.01.050.661[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.01.050.664[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.01.050.667[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.01.050.670[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.01.050.673[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.01.050.676[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.01.050.679[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.01.050.682[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.01.050.685[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.01.050.687[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.01.050.690[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.01.050.693[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.01.050.696[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.01.050.699[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.01.050.702[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.01.050.706[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.01.050.709[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.01.050.711[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.01.050.717[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.01.050.720[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.01.050.723[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.01.050.726[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.01.050.729[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.01.050.732[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.01.050.735[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.01.050.738[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.01.050.740[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.01.050.743[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.01.050.746[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.01.050.749[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.01.050.752[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.01.050.755[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.01.050.758[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.01.050.760[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.01.050.763[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.01.050.766[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.01.050.769[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.01.050.772[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.01.050.775[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.01.050.777[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.01.050.780[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.01.050.783[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.01.050.786[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.01.050.789[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.01.050.792[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.01.050.795[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.01.050.798[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.01.050.800[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.01.050.803[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.01.050.806[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.01.050.809[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.01.050.812[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.01.050.815[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.01.050.818[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.01.050.820[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.01.050.823[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.01.050.826[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.01.050.829[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.01.050.832[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.01.050.835[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.01.050.837[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.01.050.840[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.01.050.843[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.01.050.846[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.01.050.849[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.01.050.851[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.01.050.854[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.01.050.857[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.01.050.861[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.01.050.865[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.01.050.868[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.01.050.874[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.01.050.877[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.01.050.880[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.01.050.883[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.01.050.886[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.01.050.889[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.01.050.892[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.01.050.895[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.01.050.898[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.01.050.901[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.01.050.904[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.01.050.907[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.01.050.909[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.01.050.912[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.01.050.915[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.01.050.918[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.01.050.921[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.01.050.924[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.01.050.927[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.01.050.930[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.01.050.933[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.01.050.936[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.01.050.939[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.01.050.942[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.01.050.945[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.01.050.948[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.01.050.951[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.01.050.954[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.01.050.957[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.01.050.960[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.01.050.963[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.01.050.966[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.01.050.969[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.01.050.972[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.01.050.975[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.01.050.978[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.01.050.981[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.01.050.984[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.01.050.987[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.01.050.990[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.01.050.993[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.01.050.996[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.01.050.999[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.01.051.002[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.01.051.005[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.01.051.008[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.01.051.011[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.01.051.014[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.01.051.017[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.01.051.020[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.01.051.024[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.01.051.027[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.01.051.030[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.01.051.037[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.01.051.040[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.01.051.043[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.01.051.046[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.01.051.049[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.01.051.052[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.01.051.055[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.01.051.058[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.01.051.061[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.01.051.064[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.01.051.067[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.01.051.070[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.01.051.073[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.01.051.076[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.01.051.079[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.01.051.082[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.01.051.085[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.01.051.088[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.01.051.091[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.01.051.094[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.01.051.097[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.01.051.100[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.01.051.103[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.01.051.107[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.01.051.110[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.01.051.113[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.01.051.116[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.01.051.119[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.01.051.122[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.01.051.125[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.01.051.128[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.01.051.131[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.01.051.134[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.01.051.137[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.01.051.140[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.01.051.143[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.01.051.146[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.01.051.149[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.01.051.152[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.01.051.155[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.01.051.158[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.01.051.161[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.01.051.164[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.01.051.167[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.01.051.170[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.01.051.173[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.01.051.176[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.01.051.178[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.01.051.182[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.01.051.185[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.01.051.189[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.01.051.192[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.01.051.195[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.01.051.201[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.01.051.204[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.01.051.207[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.01.051.210[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.01.051.213[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.01.051.216[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.01.051.219[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.01.051.222[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.01.051.225[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.01.051.228[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.01.051.232[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.01.051.235[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.01.051.238[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.01.051.240[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.01.051.243[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.01.051.246[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.01.051.249[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.01.051.252[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.01.051.255[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.01.051.258[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.01.051.261[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.01.051.265[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.01.051.268[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.01.051.271[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.01.051.274[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.01.051.277[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.01.051.280[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.01.051.283[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.01.051.286[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.01.051.290[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.01.051.293[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.01.051.296[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.01.051.299[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.01.051.302[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.01.051.305[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.01.051.308[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.01.051.311[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.01.051.315[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.01.051.318[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.01.051.321[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.01.051.324[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.01.051.327[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.01.051.330[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.01.051.333[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.01.051.336[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.01.051.339[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.01.051.342[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.01.051.346[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.01.051.349[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.01.051.352[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.01.051.357[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.01.051.360[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.01.051.364[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.01.051.371[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.01.051.374[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.01.051.377[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.01.051.381[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.01.051.384[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.01.051.387[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.01.051.391[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.01.051.395[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.01.051.400[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.01.051.403[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.01.051.407[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.01.051.414[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.01.051.418[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.01.051.421[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.01.051.425[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.01.051.428[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.01.051.432[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.01.051.436[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.01.051.439[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.01.051.443[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.01.051.450[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.01.052.516[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.04.607.928[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.04.607.931[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.04.607.931[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.04.607.934[0m [32mI [0mload_tensors:   CPU_Mapped model buffer size =   682.03 MiB
[34m0.04.607.935[0m [32mI [0mload_tensors:        SYCL0 model buffer size = 16386.94 MiB
.............................................................................................
[34m0.10.400.408[0m [32mI [0mcommon_init_result: added <|endoftext|> logit bias = -inf
[34m0.10.400.410[0m [32mI [0mcommon_init_result: added <|im_end|> logit bias = -inf
[34m0.10.400.410[0m [32mI [0mcommon_init_result: added <|fim_pad|> logit bias = -inf
[34m0.10.400.410[0m [32mI [0mcommon_init_result: added <|repo_name|> logit bias = -inf
[34m0.10.400.410[0m [32mI [0mcommon_init_result: added <|file_sep|> logit bias = -inf
[34m0.10.400.533[0m [32mI [0mllama_context: constructing llama_context
[34m0.10.400.534[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.10.400.534[0m [32mI [0mllama_context: n_ctx         = 224256
[34m0.10.400.534[0m [32mI [0mllama_context: n_ctx_seq     = 224256
[34m0.10.400.534[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.10.400.535[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.10.400.535[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.10.400.535[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.10.400.535[0m [32mI [0mllama_context: kv_unified    = false
[34m0.10.400.537[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.10.400.538[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.10.400.538[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.10.400.539[0m [35mW llama_context: n_ctx_seq (224256) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.10.400.541[0m [32mI [0m[MTP-DIAG] ggml_backend_sycl_init(device=0) - backend #3 created
[34m0.10.400.548[0m [33mD set_abort_callback: call
[0m[34m0.10.400.620[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.10.401.676[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.10.401.677[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.10.401.677[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.10.401.679[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.10.401.682[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.10.401.683[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.10.401.683[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.10.401.683[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.10.401.684[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.10.401.684[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.10.401.684[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.10.401.684[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.10.401.686[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.10.401.686[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.10.401.686[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.10.401.686[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.10.401.687[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.10.401.687[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.10.401.687[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.10.401.687[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.10.401.688[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.10.401.688[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.10.401.688[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.10.401.688[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.10.401.688[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.10.401.688[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.10.401.688[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.10.401.689[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.10.401.689[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.10.401.689[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.10.401.689[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.10.401.689[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.10.401.691[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.10.401.691[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.10.401.691[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.10.401.691[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.10.401.691[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.10.401.692[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.10.401.692[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.10.401.692[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.10.401.692[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.10.401.692[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.10.401.692[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.10.401.692[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.10.401.693[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.10.401.693[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.10.401.693[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.10.401.693[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.10.401.693[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.10.401.693[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.10.401.693[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.10.401.694[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.10.401.695[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.10.401.695[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.10.401.695[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.10.401.695[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.10.401.696[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.10.401.696[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.10.401.696[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.10.401.696[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.10.401.697[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.10.401.697[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.10.401.697[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.10.401.697[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.10.401.697[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.10.403.505[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size = 14016.00 MiB
[34m0.10.503.349[0m [32mI [0mllama_kv_cache: size = 14016.00 MiB (224256 cells,  16 layers,  1/1 seqs), K (f16): 7008.00 MiB, V (f16): 7008.00 MiB
[34m0.10.503.351[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.10.503.351[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.10.503.354[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.10.503.357[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.10.503.357[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.10.503.358[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.10.503.358[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.10.503.358[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.10.503.358[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.10.503.358[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.10.503.359[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.10.503.359[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.10.503.359[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.10.503.360[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.10.503.360[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.10.503.360[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.10.503.360[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.10.503.360[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.10.503.360[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.10.503.361[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.10.503.361[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.10.503.361[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.10.503.361[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.10.503.361[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.10.503.362[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.10.503.362[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.10.503.362[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.10.503.362[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.10.503.362[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.10.503.363[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.10.503.363[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.10.503.363[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.10.503.363[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.10.503.363[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.10.503.363[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.10.503.364[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.10.503.364[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.10.503.364[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.10.503.364[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.10.503.364[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.10.503.365[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.10.503.365[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.10.503.365[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.10.503.365[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.10.503.365[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.10.503.366[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.10.503.366[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.10.503.366[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.10.503.366[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.10.503.366[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.10.503.367[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.10.503.367[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.10.503.367[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.10.503.367[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.10.503.367[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.10.503.368[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.10.503.368[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.10.503.368[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.10.503.368[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.10.503.368[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.10.503.369[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.10.503.369[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.10.503.369[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.10.503.369[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.10.503.369[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.10.503.370[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.10.503.370[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.10.503.516[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   149.62 MiB
[34m0.10.503.518[0m [32mI [0mllama_memory_recurrent: size =  149.62 MiB (     1 cells,  65 layers,  1 seqs  0 rs_seq), R (f32):    5.62 MiB, S (f32):  144.00 MiB
[34m0.10.503.519[0m [33mD llama_context: enumerating backends
[0m[34m0.10.503.522[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.10.503.522[0m [32mI [0msched_reserve: reserving ...
[34m0.10.503.523[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.10.505.395[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.10.505.398[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.10.505.399[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.10.506.031[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.10.506.032[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.10.506.032[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.10.506.553[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.10.506.554[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.10.507.076[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.10.507.077[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.10.508.103[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.10.508.890[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.10.509.670[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   713.02 MiB
[34m0.10.509.672[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   458.02 MiB
[34m0.10.509.672[0m [32mI [0msched_reserve: graph nodes  = 3704
[34m0.10.509.672[0m [32mI [0msched_reserve: graph splits = 2
[34m0.10.509.673[0m [32mI [0msched_reserve: reserve took 6.15 ms, sched copies = 1
[34m0.10.509.752[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.10.509.753[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.10.509.753[0m [32mI [0mcommon_init_from_params: warming up the model with an empty run - please wait ... (--no-warmup to disable)
[34m0.10.509.754[0m [33mD set_warmup: value = 1
[0m[34m0.10.509.794[0m [32mI [0m[MTP-DIAG] [??] graph REBUILD (ubatch.n_tokens=2, n_outputs=1)
[34m0.10.510.158[0m [32mI [0m[MTP-DIAG] [??] graph build time: 0.361 ms
[34m0.10.510.570[0m [32mI [0m[MTP-DIAG] [??] graph alloc time: 0.410 ms
[34m0.10.510.586[0m [32mI [0m[MTP-DIAG] [??] graph set inputs time: 0.015 ms, reused=0
[34m0.10.521.058[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.10.521.059[0m [32mI [0m[MTP-DIAG] SYCL graph_compute: use_sycl_graph=0, g_ggml_sycl_disable_graph=0
[34m0.10.768.056[0m [32mI [0m[MTP-DIAG] [??] graph compute time: 257.464 ms
[34m0.10.923.173[0m [32mI [0m[MTP-DIAG] decode D2H: total=155.112 ms, logits=155.112 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.10.935.099[0m [33mD set_warmup: value = 0
[0m[34m0.10.935.112[0m [32mI [0msrv    load_model: initializing slots, n_slots = 1
[34m0.10.946.429[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 1)
[34m0.10.946.434[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.10.946.644[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.10.953.410[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 6.974 ms
[34m0.11.098.967[0m [32mI [0m[MTP-DIAG] decode D2H: total=145.553 ms, logits=145.553 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.11.098.973[0m [32mI [0mcommon_context_can_seq_rm: the context does not support partial sequence removal
[34m0.11.110.370[0m [35mW srv    load_model: speculative decoding will use checkpoints
[0m[34m0.11.110.374[0m [35mW common_speculative_init: no implementations specified for speculative decoding
[0m[34m0.11.110.375[0m [32mI [0mslot   load_model: id  0 | task -1 | new slot, n_ctx = 224256
[34m0.11.110.376[0m [33mD slot        reset: id  0 | task -1 | 
[0m[34m0.11.110.438[0m [32mI [0msrv    load_model: prompt cache is enabled, size limit: 8192 MiB
[34m0.11.110.438[0m [32mI [0msrv    load_model: use `--cache-ram 0` to disable the prompt cache
[34m0.11.110.438[0m [32mI [0msrv    load_model: for more info see https://github.com/ggml-org/llama.cpp/pull/16391
[34m0.11.113.587[0m [35mW srv          init: --cache-idle-slots requires --kv-unified, disabling
[0m[34m0.11.116.202[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.116.205[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.116.205[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.117.887[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.119.117[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.120.733[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.121.540[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.124.502[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.125.303[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.125.304[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.125.304[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.125.304[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.125.304[0m [33mD content_mode: PLAIN
[0m[34m0.11.125.305[0m [33mD content_start: ''
[0m[34m0.11.125.305[0m [33mD content_end: ''
[0m[34m0.11.125.305[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.125.305[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.125.305[0m [33mD supports_tools: true
[0m[34m0.11.125.305[0m [33mD supports_parallel_calls: true
[0m[34m0.11.125.305[0m [33mD tool_section_start: ''
[0m[34m0.11.125.305[0m [33mD tool_section_end: ''
[0m[34m0.11.125.305[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.125.306[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.125.306[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.125.306[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.125.306[0m [33mD func_close: '</function>
'
[0m[34m0.11.125.306[0m [33mD call_id_prefix: ''
[0m[34m0.11.125.306[0m [33mD call_id_suffix: ''
[0m[34m0.11.125.306[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.125.306[0m [33mD args_start: ''
[0m[34m0.11.125.306[0m [33mD args_end: ''
[0m[34m0.11.125.306[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.125.306[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.125.306[0m [33mD arg_value_prefix: ''
[0m[34m0.11.125.307[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.125.307[0m [33mD name_field: 'name'
[0m[34m0.11.125.307[0m [33mD args_field: 'arguments'
[0m[34m0.11.125.307[0m [33mD id_field: ''
[0m[34m0.11.125.307[0m [33mD gen_id_field: ''
[0m[34m0.11.125.307[0m [33mD parameter_order: ''
[0m[34m0.11.125.307[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.126.364[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Epsilon, Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.126.367[0m [32mI [0minit: chat template, example_format: '<|im_start|>system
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
[34m0.11.126.386[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.126.386[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.126.386[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.127.833[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.129.064[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.130.700[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.131.509[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.134.461[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.135.272[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.135.272[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.135.273[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.135.273[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.135.273[0m [33mD content_mode: PLAIN
[0m[34m0.11.135.273[0m [33mD content_start: ''
[0m[34m0.11.135.273[0m [33mD content_end: ''
[0m[34m0.11.135.273[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.135.273[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.135.273[0m [33mD supports_tools: true
[0m[34m0.11.135.273[0m [33mD supports_parallel_calls: true
[0m[34m0.11.135.274[0m [33mD tool_section_start: ''
[0m[34m0.11.135.274[0m [33mD tool_section_end: ''
[0m[34m0.11.135.274[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.135.274[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.135.274[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.135.274[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.135.274[0m [33mD func_close: '</function>
'
[0m[34m0.11.135.274[0m [33mD call_id_prefix: ''
[0m[34m0.11.135.274[0m [33mD call_id_suffix: ''
[0m[34m0.11.135.274[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.135.274[0m [33mD args_start: ''
[0m[34m0.11.135.274[0m [33mD args_end: ''
[0m[34m0.11.135.275[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.135.275[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.135.275[0m [33mD arg_value_prefix: ''
[0m[34m0.11.135.275[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.135.275[0m [33mD name_field: 'name'
[0m[34m0.11.135.275[0m [33mD args_field: 'arguments'
[0m[34m0.11.135.275[0m [33mD id_field: ''
[0m[34m0.11.135.275[0m [33mD gen_id_field: ''
[0m[34m0.11.135.275[0m [33mD parameter_order: ''
[0m[34m0.11.135.275[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.135.821[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.135.824[0m [32mI [0msrv          init: init: chat template, thinking = 1
[34m0.11.136.029[0m [33mD que    start_loop: processing new tasks
[0m[34m0.11.136.032[0m [33mD que    start_loop: update slots
[0m[34m0.11.136.038[0m [32mI [0msrv  update_slots: all slots are idle
[34m0.11.136.038[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.11.136.168[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.136.168[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.136.168[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.137.690[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.138.965[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.140.635[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.141.480[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.144.536[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.145.371[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.145.373[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.145.373[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.145.373[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.145.373[0m [33mD content_mode: PLAIN
[0m[34m0.11.145.373[0m [33mD content_start: ''
[0m[34m0.11.145.373[0m [33mD content_end: ''
[0m[34m0.11.145.374[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.145.374[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.145.374[0m [33mD supports_tools: true
[0m[34m0.11.145.374[0m [33mD supports_parallel_calls: true
[0m[34m0.11.145.374[0m [33mD tool_section_start: ''
[0m[34m0.11.145.374[0m [33mD tool_section_end: ''
[0m[34m0.11.145.374[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.145.374[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.145.374[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.145.374[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.145.375[0m [33mD func_close: '</function>
'
[0m[34m0.11.145.375[0m [33mD call_id_prefix: ''
[0m[34m0.11.145.375[0m [33mD call_id_suffix: ''
[0m[34m0.11.145.375[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.145.375[0m [33mD args_start: ''
[0m[34m0.11.145.375[0m [33mD args_end: ''
[0m[34m0.11.145.375[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.145.375[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.145.375[0m [33mD arg_value_prefix: ''
[0m[34m0.11.145.375[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.145.375[0m [33mD name_field: 'name'
[0m[34m0.11.145.375[0m [33mD args_field: 'arguments'
[0m[34m0.11.145.376[0m [33mD id_field: ''
[0m[34m0.11.145.376[0m [33mD gen_id_field: ''
[0m[34m0.11.145.376[0m [33mD parameter_order: ''
[0m[34m0.11.145.376[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.145.928[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.145.946[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.11.145.946[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.11.145.946[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.11.147.438[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.11.148.720[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.11.150.411[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.11.151.256[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.11.154.310[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.11.155.141[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.11.155.142[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.11.155.142[0m [33mD reasoning_start: '<think>
'
[0m[34m0.11.155.142[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.11.155.142[0m [33mD content_mode: PLAIN
[0m[34m0.11.155.142[0m [33mD content_start: ''
[0m[34m0.11.155.143[0m [33mD content_end: ''
[0m[34m0.11.155.143[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.11.155.143[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.11.155.143[0m [33mD supports_tools: true
[0m[34m0.11.155.143[0m [33mD supports_parallel_calls: true
[0m[34m0.11.155.143[0m [33mD tool_section_start: ''
[0m[34m0.11.155.143[0m [33mD tool_section_end: ''
[0m[34m0.11.155.143[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.11.155.143[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.11.155.143[0m [33mD func_name_prefix: '<function='
[0m[34m0.11.155.143[0m [33mD func_name_suffix: '>
'
[0m[34m0.11.155.143[0m [33mD func_close: '</function>
'
[0m[34m0.11.155.143[0m [33mD call_id_prefix: ''
[0m[34m0.11.155.144[0m [33mD call_id_suffix: ''
[0m[34m0.11.155.144[0m [33mD call_id_pos: 'NONE'
[0m[34m0.11.155.144[0m [33mD args_start: ''
[0m[34m0.11.155.144[0m [33mD args_end: ''
[0m[34m0.11.155.144[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.11.155.144[0m [33mD arg_name_suffix: '>
'
[0m[34m0.11.155.144[0m [33mD arg_value_prefix: ''
[0m[34m0.11.155.144[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.11.155.144[0m [33mD name_field: 'name'
[0m[34m0.11.155.144[0m [33mD args_field: 'arguments'
[0m[34m0.11.155.144[0m [33mD id_field: ''
[0m[34m0.11.155.144[0m [33mD gen_id_field: ''
[0m[34m0.11.155.145[0m [33mD parameter_order: ''
[0m[34m0.11.155.145[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.11.155.711[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.11.155.831[0m [33mD res  add_waiting_: add task 0 to waiting list. current waiting = 0 (before add)
[0m[34m0.11.155.833[0m [33mD que          post: new task, id = 0, front = 0
[0m[34m0.11.155.948[0m [32mI [0mslot get_availabl: id  0 | task -1 | selected slot by LRU, t_last = -1
[34m0.11.155.949[0m [32mI [0msrv  get_availabl: updating prompt cache
[34m0.11.155.951[0m [32mI [0msrv          load:  - looking for better prompt, base f_keep = -1.000, sim = 0.000
[34m0.11.155.953[0m [32mI [0msrv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 224256 tokens, 8589934592 est)
[34m0.11.155.954[0m [32mI [0msrv  get_availabl: prompt cache update took 0.01 ms
[34m0.11.155.963[0m [33mD slot launch_slot_: id  0 | task -1 | launching slot : {"id":0,"n_ctx":224256,"speculative":false,"is_processing":false}
[0m[34m0.11.155.972[0m [33mD common_sampler_init: prefill token: 248045 = <|im_start|>
[0m[34m0.11.155.972[0m [33mD common_sampler_init: prefill token: 74455 = assistant
[0m[34m0.11.155.972[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.11.155.973[0m [33mD common_sampler_init: prefill token: 248068 = <think>
[0m[34m0.11.155.973[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.11.155.988[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler chain: logits -> ?penalties -> ?dry -> ?top-n-sigma -> top-k -> ?typical -> top-p -> min-p -> ?xtc -> temp-ext -> dist 
[34m0.11.155.998[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler params: 
	repeat_last_n = 64, repeat_penalty = 1.000, frequency_penalty = 0.000, presence_penalty = 0.000
	dry_multiplier = 0.000, dry_base = 1.750, dry_allowed_length = 2, dry_penalty_last_n = -1
	top_k = 40, top_p = 0.950, min_p = 0.050, xtc_probability = 0.000, xtc_threshold = 0.100, typical_p = 1.000, top_n_sigma = -1.000, temp = 0.800
	mirostat = 0, mirostat_lr = 0.100, mirostat_ent = 5.000, adaptive_target = -1.000, adaptive_decay = 0.900
[34m0.11.155.999[0m [32mI [0mslot launch_slot_: id  0 | task 0 | processing task, is_child = 0
[34m0.11.155.999[0m [33mD que    start_loop: update slots
[0m[34m0.11.156.000[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.11.156.000[0m [33mD que          post: new task, id = 1, front = 0
[0m[34m0.11.156.003[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.001 ms
[34m0.11.156.004[0m [32mI [0mslot update_slots: id  0 | task 0 | new prompt, n_ctx_slot = 224256, n_keep = 0, task.n_tokens = 18
[34m0.11.156.006[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
[34m0.11.156.161[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = -1, pos_max = -1
[0m[34m0.11.156.162[0m [33mD srv  update_slots: decoding batch, n_tokens = 14
[0m[34m0.11.156.163[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.11.156.164[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.11.156.165[0m [33mD set_embeddings: value = 0
[0m[34m0.11.156.221[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=14, n_outputs=0)
[34m0.11.156.662[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 0.404 ms
[34m0.11.157.065[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 0.401 ms
[34m0.11.157.075[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.008 ms, reused=1
[34m0.11.157.536[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.11.512.467[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 355.387 ms
[34m0.11.512.472[0m [32mI [0m[MTP-DIAG] decode D2H: total=0.001 ms, logits=0.000 ms (0 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.11.512.476[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 356.309 ms (n_tokens=14)
[34m0.11.792.028[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 279.549 ms
[34m0.11.792.032[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.002 ms
[34m0.11.792.033[0m [33mD srv  update_slots: run slots completed
[0m[34m0.11.792.034[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.11.792.034[0m [33mD que    start_loop: processing new tasks
[0m[34m0.11.792.036[0m [33mD que    start_loop: processing task, id = 1
[0m[34m0.11.792.037[0m [33mD que    start_loop: update slots
[0m[34m0.11.792.037[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.11.792.038[0m [33mD que          post: new task, id = 2, front = 0
[0m[34m0.11.792.041[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.001 ms
[34m0.11.792.043[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 14, memory_seq_rm [14, end)
[34m0.11.792.166[0m [32mI [0mslot init_sampler: id  0 | task 0 | init sampler, took 0.01 ms, tokens: text = 18, total = 18
[34m0.11.792.168[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = 13, pos_max = 13
[0m[34m0.11.792.168[0m [33mD srv  update_slots: decoding batch, n_tokens = 4
[0m[34m0.11.792.169[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.11.792.170[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.11.792.170[0m [33mD set_embeddings: value = 0
[0m[34m0.11.792.201[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=4, n_outputs=1)
[34m0.11.792.625[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 0.391 ms
[34m0.11.793.053[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 0.426 ms
[34m0.11.793.058[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.004 ms, reused=1
[34m0.11.793.223[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.11.800.968[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 7.908 ms
[34m0.12.088.446[0m [32mI [0m[MTP-DIAG] decode D2H: total=287.473 ms, logits=287.472 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.088.449[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 296.278 ms (n_tokens=4)
[34m0.12.088.456[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.006 ms
[34m0.12.088.457[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.088.792[0m [33mD [MTP-DIAG] set_logits[idx=3]: 0.324 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.088.794[0m [33mD [MTP-DIAG] common_sampler_sample[idx=3]: synchronize=0.001 ms, set_logits=0.334 ms
[0m[34m0.12.088.899[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.088.900[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.088.905[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 1, n_remaining = 63, next token:  8160 'Here'
[0m[34m0.12.088.905[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.088.906[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.088.906[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.088.908[0m [33mD que    start_loop: processing task, id = 2
[0m[34m0.12.088.909[0m [33mD que    start_loop: update slots
[0m[34m0.12.088.909[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.088.910[0m [33mD que          post: new task, id = 3, front = 0
[0m[34m0.12.088.912[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.088.913[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=8160, n_ctx = 224256, n_tokens = 18, truncated = 0
[0m[34m0.12.088.915[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.088.916[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.088.916[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.088.916[0m [33mD set_embeddings: value = 0
[0m[34m0.12.088.941[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.12.089.310[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph build time: 0.329 ms
[34m0.12.089.693[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph alloc time: 0.382 ms
[34m0.12.089.697[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.12.089.911[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.103.408[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 13.707 ms
[34m0.12.490.446[0m [32mI [0m[MTP-DIAG] decode D2H: total=387.031 ms, logits=387.031 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.490.451[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 401.534 ms (n_tokens=1)
[34m0.12.491.469[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 1.016 ms
[34m0.12.491.471[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.491.646[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.168 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.491.647[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.002 ms, set_logits=0.173 ms
[0m[34m0.12.491.775[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.491.776[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.491.778[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 2, n_remaining = 62, next token:   579 ''s'
[0m[34m0.12.491.779[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.491.779[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.491.779[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.491.783[0m [33mD que    start_loop: processing task, id = 3
[0m[34m0.12.491.783[0m [33mD que    start_loop: update slots
[0m[34m0.12.491.784[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.491.785[0m [33mD que          post: new task, id = 4, front = 0
[0m[34m0.12.491.787[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.491.788[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=579, n_ctx = 224256, n_tokens = 19, truncated = 0
[0m[34m0.12.491.789[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.491.790[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.491.790[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.491.791[0m [33mD set_embeddings: value = 0
[0m[34m0.12.491.813[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 2)
[34m0.12.491.827[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.013 ms, reused=1
[34m0.12.491.968[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.497.689[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.860 ms
[34m0.12.538.971[0m [32mI [0m[MTP-DIAG] decode D2H: total=41.280 ms, logits=41.279 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.538.975[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 47.183 ms (n_tokens=1)
[34m0.12.538.979[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.005 ms
[34m0.12.538.980[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.539.092[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.109 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.539.093[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.112 ms
[0m[34m0.12.539.199[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.539.200[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.539.201[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 3, n_remaining = 61, next token:   264 ' a'
[0m[34m0.12.539.201[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.539.202[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.539.202[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.539.203[0m [33mD que    start_loop: processing task, id = 4
[0m[34m0.12.539.204[0m [33mD que    start_loop: update slots
[0m[34m0.12.539.204[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.539.204[0m [33mD que          post: new task, id = 5, front = 0
[0m[34m0.12.539.205[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.539.206[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=264, n_ctx = 224256, n_tokens = 20, truncated = 0
[0m[34m0.12.539.206[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.539.207[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.539.208[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.539.208[0m [33mD set_embeddings: value = 0
[0m[34m0.12.539.224[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 3)
[34m0.12.539.226[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.12.539.300[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.544.792[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.564 ms
[34m0.12.587.123[0m [32mI [0m[MTP-DIAG] decode D2H: total=42.328 ms, logits=42.328 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.587.126[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 47.918 ms (n_tokens=1)
[34m0.12.587.130[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.12.587.130[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.587.243[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.111 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.587.244[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.114 ms
[0m[34m0.12.587.352[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.587.353[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.587.354[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 4, n_remaining = 60, next token:  7047 ' thinking'
[0m[34m0.12.587.358[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.587.358[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.587.358[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.587.359[0m [33mD que    start_loop: processing task, id = 5
[0m[34m0.12.587.360[0m [33mD que    start_loop: update slots
[0m[34m0.12.587.360[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.587.360[0m [33mD que          post: new task, id = 6, front = 0
[0m[34m0.12.587.361[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.587.362[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=7047, n_ctx = 224256, n_tokens = 21, truncated = 0
[0m[34m0.12.587.362[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.587.362[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.587.363[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.587.363[0m [33mD set_embeddings: value = 0
[0m[34m0.12.587.374[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 4)
[34m0.12.587.376[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.12.587.453[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.592.848[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.471 ms
[34m0.12.635.808[0m [32mI [0m[MTP-DIAG] decode D2H: total=42.957 ms, logits=42.957 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.635.811[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 48.448 ms (n_tokens=1)
[34m0.12.635.815[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.12.635.815[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.635.928[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.110 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.635.929[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.113 ms
[0m[34m0.12.636.042[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.636.042[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.636.044[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 5, n_remaining = 59, next token:  1817 ' process'
[0m[34m0.12.636.044[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.636.044[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.636.044[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.636.045[0m [33mD que    start_loop: processing task, id = 6
[0m[34m0.12.636.046[0m [33mD que    start_loop: update slots
[0m[34m0.12.636.046[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.636.047[0m [33mD que          post: new task, id = 7, front = 0
[0m[34m0.12.636.047[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.636.048[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=1817, n_ctx = 224256, n_tokens = 22, truncated = 0
[0m[34m0.12.636.048[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.636.049[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.636.049[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.636.049[0m [33mD set_embeddings: value = 0
[0m[34m0.12.636.064[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 5)
[34m0.12.636.066[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.12.636.135[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.641.525[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.458 ms
[34m0.12.684.844[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.316 ms, logits=43.316 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.684.846[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 48.796 ms (n_tokens=1)
[34m0.12.684.850[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.12.684.850[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.684.956[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.684.957[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.12.685.051[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.685.052[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.685.053[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 6, n_remaining = 58, next token:    25 ':'
[0m[34m0.12.685.053[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.685.054[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.685.054[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.685.056[0m [33mD que    start_loop: processing task, id = 7
[0m[34m0.12.685.056[0m [33mD que    start_loop: update slots
[0m[34m0.12.685.056[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.685.057[0m [33mD que          post: new task, id = 8, front = 0
[0m[34m0.12.685.058[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.685.058[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=25, n_ctx = 224256, n_tokens = 23, truncated = 0
[0m[34m0.12.685.059[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.685.059[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.685.059[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.685.059[0m [33mD set_embeddings: value = 0
[0m[34m0.12.685.074[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 6)
[34m0.12.685.076[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.12.685.144[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.690.499[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.423 ms
[34m0.12.734.184[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.682 ms, logits=43.682 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.734.186[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.126 ms (n_tokens=1)
[34m0.12.734.189[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.004 ms
[34m0.12.734.189[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.734.296[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.734.297[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.12.734.412[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.734.412[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.734.413[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 7, n_remaining = 57, next token:   271 '

'
[0m[34m0.12.734.414[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.734.414[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.734.414[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.734.415[0m [33mD que    start_loop: processing task, id = 8
[0m[34m0.12.734.416[0m [33mD que    start_loop: update slots
[0m[34m0.12.734.416[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.734.417[0m [33mD que          post: new task, id = 9, front = 0
[0m[34m0.12.734.418[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.734.418[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=271, n_ctx = 224256, n_tokens = 24, truncated = 0
[0m[34m0.12.734.419[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.734.419[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.734.419[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.734.419[0m [33mD set_embeddings: value = 0
[0m[34m0.12.734.429[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 7)
[34m0.12.734.431[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.12.734.591[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.740.015[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.583 ms
[34m0.12.783.607[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.590 ms, logits=43.590 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.783.610[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.190 ms (n_tokens=1)
[34m0.12.783.614[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.12.783.614[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.783.719[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.103 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.783.721[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.106 ms
[0m[34m0.12.783.812[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.783.812[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.783.813[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 8, n_remaining = 56, next token:    16 '1'
[0m[34m0.12.783.814[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.783.814[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.783.814[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.783.815[0m [33mD que    start_loop: processing task, id = 9
[0m[34m0.12.783.815[0m [33mD que    start_loop: update slots
[0m[34m0.12.783.815[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.783.816[0m [33mD que          post: new task, id = 10, front = 0
[0m[34m0.12.783.817[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.783.822[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=16, n_ctx = 224256, n_tokens = 25, truncated = 0
[0m[34m0.12.783.823[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.783.823[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.783.824[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.783.824[0m [33mD set_embeddings: value = 0
[0m[34m0.12.783.834[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 8)
[34m0.12.783.837[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.12.783.924[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.789.269[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.431 ms
[34m0.12.833.017[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.746 ms, logits=43.746 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.833.020[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.196 ms (n_tokens=1)
[34m0.12.833.024[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.004 ms
[34m0.12.833.025[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.833.132[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.833.133[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m0.12.833.224[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.833.224[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.833.226[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 9, n_remaining = 55, next token:    13 '.'
[0m[34m0.12.833.226[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.833.226[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.833.226[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.833.228[0m [33mD que    start_loop: processing task, id = 10
[0m[34m0.12.833.228[0m [33mD que    start_loop: update slots
[0m[34m0.12.833.228[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.833.229[0m [33mD que          post: new task, id = 11, front = 0
[0m[34m0.12.833.230[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.833.230[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=13, n_ctx = 224256, n_tokens = 26, truncated = 0
[0m[34m0.12.833.231[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.833.231[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.833.231[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.833.231[0m [33mD set_embeddings: value = 0
[0m[34m0.12.833.243[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 9)
[34m0.12.833.246[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.12.833.327[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.838.706[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.460 ms
[34m0.12.882.624[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.917 ms, logits=43.917 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.882.626[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.394 ms (n_tokens=1)
[34m0.12.882.630[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.12.882.630[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.882.736[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.882.737[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.12.882.823[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.882.824[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.882.825[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 10, n_remaining = 54, next token:   220 ' '
[0m[34m0.12.882.826[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.882.826[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.882.826[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.882.827[0m [33mD que    start_loop: processing task, id = 11
[0m[34m0.12.882.827[0m [33mD que    start_loop: update slots
[0m[34m0.12.882.827[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.882.828[0m [33mD que          post: new task, id = 12, front = 0
[0m[34m0.12.882.829[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.882.829[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=220, n_ctx = 224256, n_tokens = 27, truncated = 0
[0m[34m0.12.882.829[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.882.830[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.882.830[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.882.830[0m [33mD set_embeddings: value = 0
[0m[34m0.12.882.840[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 10)
[34m0.12.882.841[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.12.882.910[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.888.327[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.485 ms
[34m0.12.932.102[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.773 ms, logits=43.773 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.932.104[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.273 ms (n_tokens=1)
[34m0.12.932.108[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.12.932.108[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.932.213[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.103 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.932.214[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.12.932.303[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.932.303[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.932.304[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 11, n_remaining = 53, next token:  2972 ' **'
[0m[34m0.12.932.305[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.932.305[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.932.305[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.932.306[0m [33mD que    start_loop: processing task, id = 12
[0m[34m0.12.932.306[0m [33mD que    start_loop: update slots
[0m[34m0.12.932.306[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.932.307[0m [33mD que          post: new task, id = 13, front = 0
[0m[34m0.12.932.307[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.932.308[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2972, n_ctx = 224256, n_tokens = 28, truncated = 0
[0m[34m0.12.932.308[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.932.308[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.932.309[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.932.309[0m [33mD set_embeddings: value = 0
[0m[34m0.12.932.318[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 11)
[34m0.12.932.320[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.12.932.400[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.937.735[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.414 ms
[34m0.12.981.633[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.896 ms, logits=43.896 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.12.981.635[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.326 ms (n_tokens=1)
[34m0.12.981.638[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.004 ms
[34m0.12.981.638[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.12.981.744[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.12.981.745[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.12.981.833[0m [33mD res          send: sending result for task id = 0
[0m[34m0.12.981.834[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.12.981.835[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 12, n_remaining = 52, next token:  2014 'An'
[0m[34m0.12.981.835[0m [33mD srv  update_slots: run slots completed
[0m[34m0.12.981.836[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.12.981.836[0m [33mD que    start_loop: processing new tasks
[0m[34m0.12.981.837[0m [33mD que    start_loop: processing task, id = 13
[0m[34m0.12.981.837[0m [33mD que    start_loop: update slots
[0m[34m0.12.981.837[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.12.981.838[0m [33mD que          post: new task, id = 14, front = 0
[0m[34m0.12.981.838[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.12.981.839[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2014, n_ctx = 224256, n_tokens = 29, truncated = 0
[0m[34m0.12.981.839[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.12.981.839[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.981.839[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.981.840[0m [33mD set_embeddings: value = 0
[0m[34m0.12.981.849[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 12)
[34m0.12.981.851[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.12.981.925[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.12.987.266[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.415 ms
[34m0.13.031.275[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.008 ms, logits=44.008 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.031.277[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.437 ms (n_tokens=1)
[34m0.13.031.281[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.031.281[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.031.387[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.031.388[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.13.031.502[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.031.503[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.031.504[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 13, n_remaining = 51, next token: 53983 'alyze'
[0m[34m0.13.031.504[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.031.504[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.031.505[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.031.505[0m [33mD que    start_loop: processing task, id = 14
[0m[34m0.13.031.506[0m [33mD que    start_loop: update slots
[0m[34m0.13.031.506[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.031.506[0m [33mD que          post: new task, id = 15, front = 0
[0m[34m0.13.031.507[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.031.507[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=53983, n_ctx = 224256, n_tokens = 30, truncated = 0
[0m[34m0.13.031.508[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.031.508[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.031.508[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.031.508[0m [33mD set_embeddings: value = 0
[0m[34m0.13.031.518[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 13)
[34m0.13.031.520[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.031.598[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.036.900[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.379 ms
[34m0.13.080.924[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.022 ms, logits=44.022 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.080.926[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.417 ms (n_tokens=1)
[34m0.13.080.929[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.004 ms
[34m0.13.080.929[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.081.034[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.103 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.081.035[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.13.081.148[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.081.148[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.081.150[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 14, n_remaining = 50, next token:  2570 ' User'
[0m[34m0.13.081.150[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.081.150[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.081.150[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.081.151[0m [33mD que    start_loop: processing task, id = 15
[0m[34m0.13.081.151[0m [33mD que    start_loop: update slots
[0m[34m0.13.081.151[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.081.152[0m [33mD que          post: new task, id = 16, front = 0
[0m[34m0.13.081.153[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.081.153[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2570, n_ctx = 224256, n_tokens = 31, truncated = 0
[0m[34m0.13.081.154[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.081.154[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.081.154[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.081.154[0m [33mD set_embeddings: value = 0
[0m[34m0.13.081.164[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 14)
[34m0.13.081.166[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.13.081.246[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.086.572[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.405 ms
[34m0.13.130.516[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.941 ms, logits=43.941 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.130.520[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.364 ms (n_tokens=1)
[34m0.13.130.524[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.005 ms
[34m0.13.130.525[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.130.637[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.110 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.130.638[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.112 ms
[0m[34m0.13.130.734[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.130.735[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.130.736[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 15, n_remaining = 49, next token:  5396 ' Input'
[0m[34m0.13.130.736[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.130.737[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.130.737[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.130.739[0m [33mD que    start_loop: processing task, id = 16
[0m[34m0.13.130.739[0m [33mD que    start_loop: update slots
[0m[34m0.13.130.739[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.130.740[0m [33mD que          post: new task, id = 17, front = 0
[0m[34m0.13.130.741[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.130.742[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=5396, n_ctx = 224256, n_tokens = 32, truncated = 0
[0m[34m0.13.130.742[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.130.742[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.130.742[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.130.743[0m [33mD set_embeddings: value = 0
[0m[34m0.13.130.757[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 15)
[34m0.13.130.764[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.006 ms, reused=1
[34m0.13.130.837[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.136.236[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.471 ms
[34m0.13.180.231[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.993 ms, logits=43.992 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.180.233[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.489 ms (n_tokens=1)
[34m0.13.180.237[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.180.237[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.180.343[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.180.344[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.13.180.433[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.180.434[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.180.435[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 16, n_remaining = 48, next token: 64700 ':**'
[0m[34m0.13.180.435[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.180.435[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.180.436[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.180.436[0m [33mD que    start_loop: processing task, id = 17
[0m[34m0.13.180.437[0m [33mD que    start_loop: update slots
[0m[34m0.13.180.437[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.180.437[0m [33mD que          post: new task, id = 18, front = 0
[0m[34m0.13.180.438[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.180.438[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=64700, n_ctx = 224256, n_tokens = 33, truncated = 0
[0m[34m0.13.180.439[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.180.439[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.180.439[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.180.439[0m [33mD set_embeddings: value = 0
[0m[34m0.13.180.450[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 16)
[34m0.13.180.452[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.13.180.520[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.185.933[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.480 ms
[34m0.13.229.819[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.885 ms, logits=43.885 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.229.822[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.382 ms (n_tokens=1)
[34m0.13.229.825[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.229.825[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.229.960[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.132 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.229.961[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.135 ms
[0m[34m0.13.230.052[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.230.053[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.230.054[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 17, n_remaining = 47, next token:   198 '
'
[0m[34m0.13.230.054[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.230.054[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.230.054[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.230.055[0m [33mD que    start_loop: processing task, id = 18
[0m[34m0.13.230.056[0m [33mD que    start_loop: update slots
[0m[34m0.13.230.056[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.230.056[0m [33mD que          post: new task, id = 19, front = 0
[0m[34m0.13.230.057[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.230.057[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=198, n_ctx = 224256, n_tokens = 34, truncated = 0
[0m[34m0.13.230.058[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.230.058[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.230.058[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.230.058[0m [33mD set_embeddings: value = 0
[0m[34m0.13.230.068[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 17)
[34m0.13.230.070[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.13.230.145[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.235.496[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.426 ms
[34m0.13.279.402[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.904 ms, logits=43.904 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.279.404[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.345 ms (n_tokens=1)
[34m0.13.279.408[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.279.408[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.279.516[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.279.517[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.109 ms
[0m[34m0.13.279.613[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.279.614[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.279.615[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 18, n_remaining = 46, next token:   256 '  '
[0m[34m0.13.279.615[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.279.615[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.279.615[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.279.616[0m [33mD que    start_loop: processing task, id = 19
[0m[34m0.13.279.617[0m [33mD que    start_loop: update slots
[0m[34m0.13.279.617[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.279.617[0m [33mD que          post: new task, id = 20, front = 0
[0m[34m0.13.279.619[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.279.619[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=256, n_ctx = 224256, n_tokens = 35, truncated = 0
[0m[34m0.13.279.619[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.279.620[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.279.620[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.279.620[0m [33mD set_embeddings: value = 0
[0m[34m0.13.279.632[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 18)
[34m0.13.279.635[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.279.715[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.285.075[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.440 ms
[34m0.13.328.936[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.858 ms, logits=43.858 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.328.938[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.317 ms (n_tokens=1)
[34m0.13.328.941[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.002 ms
[34m0.13.328.941[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.329.050[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.107 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.329.051[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.109 ms
[0m[34m0.13.329.183[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.329.184[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.329.185[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 19, n_remaining = 45, next token:   471 ' -'
[0m[34m0.13.329.185[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.329.185[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.329.185[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.329.186[0m [33mD que    start_loop: processing task, id = 20
[0m[34m0.13.329.186[0m [33mD que    start_loop: update slots
[0m[34m0.13.329.187[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.329.187[0m [33mD que          post: new task, id = 21, front = 0
[0m[34m0.13.329.188[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.329.188[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=471, n_ctx = 224256, n_tokens = 36, truncated = 0
[0m[34m0.13.329.188[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.329.189[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.329.189[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.329.189[0m [33mD set_embeddings: value = 0
[0m[34m0.13.329.198[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 19)
[34m0.13.329.200[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.329.294[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.334.589[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.389 ms
[34m0.13.378.578[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.987 ms, logits=43.987 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.378.580[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.391 ms (n_tokens=1)
[34m0.13.378.583[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.378.583[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.378.703[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.112 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.378.704[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.121 ms
[0m[34m0.13.378.810[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.378.810[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.378.812[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 20, n_remaining = 44, next token:  2972 ' **'
[0m[34m0.13.378.812[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.378.812[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.378.812[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.378.813[0m [33mD que    start_loop: processing task, id = 21
[0m[34m0.13.378.813[0m [33mD que    start_loop: update slots
[0m[34m0.13.378.813[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.378.814[0m [33mD que          post: new task, id = 22, front = 0
[0m[34m0.13.378.815[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.378.815[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2972, n_ctx = 224256, n_tokens = 37, truncated = 0
[0m[34m0.13.378.815[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.378.815[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.378.816[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.378.816[0m [33mD set_embeddings: value = 0
[0m[34m0.13.378.825[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 20)
[34m0.13.378.827[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.378.928[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.384.270[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.442 ms
[34m0.13.428.165[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.893 ms, logits=43.893 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.428.168[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.352 ms (n_tokens=1)
[34m0.13.428.171[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.428.171[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.428.293[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.120 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.428.294[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.123 ms
[0m[34m0.13.428.419[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.428.419[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.428.421[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 21, n_remaining = 43, next token: 25562 'Topic'
[0m[34m0.13.428.421[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.428.421[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.428.422[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.428.422[0m [33mD que    start_loop: processing task, id = 22
[0m[34m0.13.428.423[0m [33mD que    start_loop: update slots
[0m[34m0.13.428.423[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.428.423[0m [33mD que          post: new task, id = 23, front = 0
[0m[34m0.13.428.424[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.428.424[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=25562, n_ctx = 224256, n_tokens = 38, truncated = 0
[0m[34m0.13.428.425[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.428.425[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.428.425[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.428.425[0m [33mD set_embeddings: value = 0
[0m[34m0.13.428.434[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 21)
[34m0.13.428.436[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.13.428.541[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.433.810[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.372 ms
[34m0.13.477.870[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.058 ms, logits=44.058 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.477.872[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.446 ms (n_tokens=1)
[34m0.13.477.875[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.477.875[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.477.983[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.477.984[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.13.478.080[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.478.080[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.478.081[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 22, n_remaining = 42, next token: 64700 ':**'
[0m[34m0.13.478.082[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.478.082[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.478.082[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.478.083[0m [33mD que    start_loop: processing task, id = 23
[0m[34m0.13.478.083[0m [33mD que    start_loop: update slots
[0m[34m0.13.478.083[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.478.083[0m [33mD que          post: new task, id = 24, front = 0
[0m[34m0.13.478.084[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.478.085[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=64700, n_ctx = 224256, n_tokens = 39, truncated = 0
[0m[34m0.13.478.085[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.478.085[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.478.085[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.478.085[0m [33mD set_embeddings: value = 0
[0m[34m0.13.478.094[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 22)
[34m0.13.478.099[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.478.187[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.483.518[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.418 ms
[34m0.13.527.366[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.847 ms, logits=43.847 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.527.368[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.283 ms (n_tokens=1)
[34m0.13.527.372[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.527.372[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.527.480[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.527.480[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.107 ms
[0m[34m0.13.527.584[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.527.584[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.527.585[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 23, n_remaining = 41, next token: 53456 ' Quantum'
[0m[34m0.13.527.586[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.527.586[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.527.586[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.527.587[0m [33mD que    start_loop: processing task, id = 24
[0m[34m0.13.527.587[0m [33mD que    start_loop: update slots
[0m[34m0.13.527.587[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.527.588[0m [33mD que          post: new task, id = 25, front = 0
[0m[34m0.13.527.589[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.527.589[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=53456, n_ctx = 224256, n_tokens = 40, truncated = 0
[0m[34m0.13.527.589[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.527.589[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.527.590[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.527.590[0m [33mD set_embeddings: value = 0
[0m[34m0.13.527.604[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 23)
[34m0.13.527.606[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.527.702[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.533.016[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.409 ms
[34m0.13.577.080[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.062 ms, logits=44.062 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.577.082[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.492 ms (n_tokens=1)
[34m0.13.577.085[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.577.085[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.577.193[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.577.194[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.13.577.337[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.577.338[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.577.339[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 24, n_remaining = 40, next token: 23470 ' computing'
[0m[34m0.13.577.339[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.577.339[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.577.339[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.577.340[0m [33mD que    start_loop: processing task, id = 25
[0m[34m0.13.577.340[0m [33mD que    start_loop: update slots
[0m[34m0.13.577.340[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.577.341[0m [33mD que          post: new task, id = 26, front = 0
[0m[34m0.13.577.341[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.577.342[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=23470, n_ctx = 224256, n_tokens = 41, truncated = 0
[0m[34m0.13.577.342[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.577.342[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.577.342[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.577.342[0m [33mD set_embeddings: value = 0
[0m[34m0.13.577.352[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 24)
[34m0.13.577.353[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.577.451[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.582.740[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.386 ms
[34m0.13.626.820[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.079 ms, logits=44.078 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.626.822[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.479 ms (n_tokens=1)
[34m0.13.626.826[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.626.826[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.626.933[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.626.934[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.13.627.032[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.627.033[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.627.034[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 25, n_remaining = 39, next token:   198 '
'
[0m[34m0.13.627.034[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.627.034[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.627.038[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.627.039[0m [33mD que    start_loop: processing task, id = 26
[0m[34m0.13.627.039[0m [33mD que    start_loop: update slots
[0m[34m0.13.627.039[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.627.039[0m [33mD que          post: new task, id = 27, front = 0
[0m[34m0.13.627.040[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.627.040[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=198, n_ctx = 224256, n_tokens = 42, truncated = 0
[0m[34m0.13.627.041[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.627.041[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.627.041[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.627.041[0m [33mD set_embeddings: value = 0
[0m[34m0.13.627.049[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 25)
[34m0.13.627.051[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.627.157[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.632.405[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.353 ms
[34m0.13.676.647[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.241 ms, logits=44.240 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.676.649[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.607 ms (n_tokens=1)
[34m0.13.676.652[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.676.653[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.676.759[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.676.760[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.106 ms
[0m[34m0.13.676.901[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.676.901[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.676.902[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 26, n_remaining = 38, next token:   256 '  '
[0m[34m0.13.676.902[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.676.902[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.676.903[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.676.903[0m [33mD que    start_loop: processing task, id = 27
[0m[34m0.13.676.904[0m [33mD que    start_loop: update slots
[0m[34m0.13.676.904[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.676.904[0m [33mD que          post: new task, id = 28, front = 0
[0m[34m0.13.676.905[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.676.905[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=256, n_ctx = 224256, n_tokens = 43, truncated = 0
[0m[34m0.13.676.905[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.676.906[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.676.906[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.676.906[0m [33mD set_embeddings: value = 0
[0m[34m0.13.676.915[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 26)
[34m0.13.676.917[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.13.677.010[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.682.368[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.451 ms
[34m0.13.726.326[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.955 ms, logits=43.955 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.726.328[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.421 ms (n_tokens=1)
[34m0.13.726.331[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.726.332[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.726.439[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.726.439[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m0.13.726.544[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.726.545[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.726.546[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 27, n_remaining = 37, next token:   471 ' -'
[0m[34m0.13.726.546[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.726.547[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.726.547[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.726.547[0m [33mD que    start_loop: processing task, id = 28
[0m[34m0.13.726.548[0m [33mD que    start_loop: update slots
[0m[34m0.13.726.548[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.726.548[0m [33mD que          post: new task, id = 29, front = 0
[0m[34m0.13.726.549[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.726.549[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=471, n_ctx = 224256, n_tokens = 44, truncated = 0
[0m[34m0.13.726.549[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.726.553[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.726.553[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.726.553[0m [33mD set_embeddings: value = 0
[0m[34m0.13.726.562[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 27)
[34m0.13.726.564[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.13.726.658[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.731.955[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.389 ms
[34m0.13.775.964[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.008 ms, logits=44.008 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.775.967[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.413 ms (n_tokens=1)
[34m0.13.775.970[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.775.971[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.776.078[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.776.078[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.106 ms
[0m[34m0.13.776.178[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.776.179[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.776.180[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 28, n_remaining = 36, next token:  2972 ' **'
[0m[34m0.13.776.180[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.776.180[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.776.180[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.776.181[0m [33mD que    start_loop: processing task, id = 29
[0m[34m0.13.776.181[0m [33mD que    start_loop: update slots
[0m[34m0.13.776.181[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.776.182[0m [33mD que          post: new task, id = 30, front = 0
[0m[34m0.13.776.183[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.776.183[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2972, n_ctx = 224256, n_tokens = 45, truncated = 0
[0m[34m0.13.776.183[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.776.183[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.776.184[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.776.184[0m [33mD set_embeddings: value = 0
[0m[34m0.13.776.194[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 28)
[34m0.13.776.195[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.776.265[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.781.633[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.436 ms
[34m0.13.825.621[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.986 ms, logits=43.986 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.825.623[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.439 ms (n_tokens=1)
[34m0.13.825.626[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.825.627[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.825.745[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.116 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.825.746[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.118 ms
[0m[34m0.13.825.886[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.825.886[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.825.887[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 29, n_remaining = 35, next token: 17355 'Constraint'
[0m[34m0.13.825.888[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.825.888[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.825.888[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.825.889[0m [33mD que    start_loop: processing task, id = 30
[0m[34m0.13.825.889[0m [33mD que    start_loop: update slots
[0m[34m0.13.825.889[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.825.890[0m [33mD que          post: new task, id = 31, front = 0
[0m[34m0.13.825.890[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.825.891[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=17355, n_ctx = 224256, n_tokens = 46, truncated = 0
[0m[34m0.13.825.891[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.825.891[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.825.891[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.825.892[0m [33mD set_embeddings: value = 0
[0m[34m0.13.825.906[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 29)
[34m0.13.825.908[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.825.977[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.831.249[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.341 ms
[34m0.13.875.385[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.134 ms, logits=44.134 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.875.387[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.496 ms (n_tokens=1)
[34m0.13.875.391[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.875.391[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.875.498[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.875.499[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.13.875.630[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.875.631[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.875.632[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 30, n_remaining = 34, next token: 64700 ':**'
[0m[34m0.13.875.632[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.875.632[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.875.633[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.875.633[0m [33mD que    start_loop: processing task, id = 31
[0m[34m0.13.875.634[0m [33mD que    start_loop: update slots
[0m[34m0.13.875.634[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.875.634[0m [33mD que          post: new task, id = 32, front = 0
[0m[34m0.13.875.635[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.875.636[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=64700, n_ctx = 224256, n_tokens = 47, truncated = 0
[0m[34m0.13.875.636[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.875.636[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.875.636[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.875.636[0m [33mD set_embeddings: value = 0
[0m[34m0.13.875.646[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 30)
[34m0.13.875.648[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.13.875.718[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.881.097[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.448 ms
[34m0.13.925.093[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.993 ms, logits=43.993 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.925.095[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.458 ms (n_tokens=1)
[34m0.13.925.098[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.925.098[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.925.205[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.925.206[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.107 ms
[0m[34m0.13.925.323[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.925.324[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.925.325[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 31, n_remaining = 33, next token: 79091 ' Explain'
[0m[34m0.13.925.325[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.925.325[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.925.325[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.925.326[0m [33mD que    start_loop: processing task, id = 32
[0m[34m0.13.925.327[0m [33mD que    start_loop: update slots
[0m[34m0.13.925.327[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.925.327[0m [33mD que          post: new task, id = 33, front = 0
[0m[34m0.13.925.328[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.925.328[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=79091, n_ctx = 224256, n_tokens = 48, truncated = 0
[0m[34m0.13.925.328[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.925.329[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.925.329[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.925.329[0m [33mD set_embeddings: value = 0
[0m[34m0.13.925.339[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 31)
[34m0.13.925.340[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.925.409[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.930.718[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.377 ms
[34m0.13.974.749[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.029 ms, logits=44.028 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.13.974.751[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.421 ms (n_tokens=1)
[34m0.13.974.754[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.13.974.754[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.13.974.862[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.13.974.863[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.13.974.978[0m [33mD res          send: sending result for task id = 0
[0m[34m0.13.974.979[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.13.974.980[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 32, n_remaining = 32, next token:   424 ' it'
[0m[34m0.13.974.980[0m [33mD srv  update_slots: run slots completed
[0m[34m0.13.974.980[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.13.974.980[0m [33mD que    start_loop: processing new tasks
[0m[34m0.13.974.981[0m [33mD que    start_loop: processing task, id = 33
[0m[34m0.13.974.982[0m [33mD que    start_loop: update slots
[0m[34m0.13.974.982[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.13.974.982[0m [33mD que          post: new task, id = 34, front = 0
[0m[34m0.13.974.983[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.13.974.983[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=424, n_ctx = 224256, n_tokens = 49, truncated = 0
[0m[34m0.13.974.983[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.13.974.984[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.13.974.984[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.13.974.984[0m [33mD set_embeddings: value = 0
[0m[34m0.13.974.993[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 32)
[34m0.13.974.996[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.13.975.066[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.13.980.386[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.390 ms
[34m0.14.024.352[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.964 ms, logits=43.964 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.024.354[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.369 ms (n_tokens=1)
[34m0.14.024.357[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.002 ms
[34m0.14.024.357[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.024.465[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.024.466[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.14.024.610[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.024.610[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.024.611[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 33, n_remaining = 31, next token:   303 ' in'
[0m[34m0.14.024.612[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.024.612[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.024.612[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.024.613[0m [33mD que    start_loop: processing task, id = 34
[0m[34m0.14.024.613[0m [33mD que    start_loop: update slots
[0m[34m0.14.024.613[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.024.614[0m [33mD que          post: new task, id = 35, front = 0
[0m[34m0.14.024.614[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.024.615[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=303, n_ctx = 224256, n_tokens = 50, truncated = 0
[0m[34m0.14.024.615[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.024.615[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.024.615[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.024.615[0m [33mD set_embeddings: value = 0
[0m[34m0.14.024.625[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 33)
[34m0.14.024.626[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.024.696[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.030.007[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.380 ms
[34m0.14.073.963[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.954 ms, logits=43.954 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.073.966[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.350 ms (n_tokens=1)
[34m0.14.073.969[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.073.969[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.074.076[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.074.077[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.14.074.201[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.074.201[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.074.202[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 34, n_remaining = 30, next token:  6681 ' exactly'
[0m[34m0.14.074.203[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.074.203[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.074.203[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.074.204[0m [33mD que    start_loop: processing task, id = 35
[0m[34m0.14.074.204[0m [33mD que    start_loop: update slots
[0m[34m0.14.074.204[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.074.205[0m [33mD que          post: new task, id = 36, front = 0
[0m[34m0.14.074.205[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.074.206[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=6681, n_ctx = 224256, n_tokens = 51, truncated = 0
[0m[34m0.14.074.206[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.074.206[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.074.207[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.074.207[0m [33mD set_embeddings: value = 0
[0m[34m0.14.074.217[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 34)
[34m0.14.074.219[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.14.074.289[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.079.610[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.391 ms
[34m0.14.123.683[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.071 ms, logits=44.071 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.123.685[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.478 ms (n_tokens=1)
[34m0.14.123.688[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.123.688[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.123.797[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.107 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.123.797[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.14.123.928[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.123.929[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.123.930[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 35, n_remaining = 29, next token:   799 ' one'
[0m[34m0.14.123.931[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.123.931[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.123.931[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.123.932[0m [33mD que    start_loop: processing task, id = 36
[0m[34m0.14.123.932[0m [33mD que    start_loop: update slots
[0m[34m0.14.123.932[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.123.933[0m [33mD que          post: new task, id = 37, front = 0
[0m[34m0.14.123.933[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.123.934[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=799, n_ctx = 224256, n_tokens = 52, truncated = 0
[0m[34m0.14.123.934[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.123.934[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.123.934[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.123.934[0m [33mD set_embeddings: value = 0
[0m[34m0.14.123.944[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 35)
[34m0.14.123.946[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.14.124.016[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.129.342[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.396 ms
[34m0.14.173.449[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.106 ms, logits=44.104 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.173.452[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.517 ms (n_tokens=1)
[34m0.14.173.455[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.173.455[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.173.561[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.173.562[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.14.173.689[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.173.690[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.173.691[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 36, n_remaining = 28, next token: 11316 ' sentence'
[0m[34m0.14.173.691[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.173.691[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.173.691[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.173.692[0m [33mD que    start_loop: processing task, id = 37
[0m[34m0.14.173.692[0m [33mD que    start_loop: update slots
[0m[34m0.14.173.692[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.173.693[0m [33mD que          post: new task, id = 38, front = 0
[0m[34m0.14.173.694[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.173.694[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=11316, n_ctx = 224256, n_tokens = 53, truncated = 0
[0m[34m0.14.173.694[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.173.694[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.173.695[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.173.695[0m [33mD set_embeddings: value = 0
[0m[34m0.14.173.704[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 36)
[34m0.14.173.706[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.14.173.773[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.179.021[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.315 ms
[34m0.14.223.202[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.178 ms, logits=44.178 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.223.204[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.509 ms (n_tokens=1)
[34m0.14.223.207[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.002 ms
[34m0.14.223.207[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.223.315[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.223.315[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.107 ms
[0m[34m0.14.223.443[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.223.444[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.223.445[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 37, n_remaining = 27, next token:    13 '.'
[0m[34m0.14.223.445[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.223.445[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.223.446[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.223.446[0m [33mD que    start_loop: processing task, id = 38
[0m[34m0.14.223.447[0m [33mD que    start_loop: update slots
[0m[34m0.14.223.447[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.223.447[0m [33mD que          post: new task, id = 39, front = 0
[0m[34m0.14.223.448[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.223.448[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=13, n_ctx = 224256, n_tokens = 54, truncated = 0
[0m[34m0.14.223.448[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.223.449[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.223.449[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.223.449[0m [33mD set_embeddings: value = 0
[0m[34m0.14.223.458[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 37)
[34m0.14.223.460[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.14.223.527[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.228.796[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.336 ms
[34m0.14.272.898[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.100 ms, logits=44.100 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.272.900[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.450 ms (n_tokens=1)
[34m0.14.272.903[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.272.903[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.273.011[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.273.012[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.14.273.135[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.273.136[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.273.137[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 38, n_remaining = 26, next token:   271 '

'
[0m[34m0.14.273.137[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.273.138[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.273.138[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.273.139[0m [33mD que    start_loop: processing task, id = 39
[0m[34m0.14.273.139[0m [33mD que    start_loop: update slots
[0m[34m0.14.273.139[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.273.139[0m [33mD que          post: new task, id = 40, front = 0
[0m[34m0.14.273.140[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.273.140[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=271, n_ctx = 224256, n_tokens = 55, truncated = 0
[0m[34m0.14.273.141[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.273.141[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.273.141[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.273.141[0m [33mD set_embeddings: value = 0
[0m[34m0.14.273.150[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 38)
[34m0.14.273.152[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.273.221[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.278.592[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.440 ms
[34m0.14.322.622[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.028 ms, logits=44.028 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.322.624[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.482 ms (n_tokens=1)
[34m0.14.322.628[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.322.628[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.322.734[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.322.735[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.14.322.883[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.322.884[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.322.885[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 39, n_remaining = 25, next token:    17 '2'
[0m[34m0.14.322.885[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.322.886[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.322.886[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.322.887[0m [33mD que    start_loop: processing task, id = 40
[0m[34m0.14.322.887[0m [33mD que    start_loop: update slots
[0m[34m0.14.322.887[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.322.887[0m [33mD que          post: new task, id = 41, front = 0
[0m[34m0.14.322.888[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.322.889[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=17, n_ctx = 224256, n_tokens = 56, truncated = 0
[0m[34m0.14.322.889[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.322.889[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.322.889[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.322.889[0m [33mD set_embeddings: value = 0
[0m[34m0.14.322.899[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 39)
[34m0.14.322.901[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.322.972[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.328.286[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.384 ms
[34m0.14.372.409[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.121 ms, logits=44.121 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.372.411[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.522 ms (n_tokens=1)
[34m0.14.372.415[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.372.415[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.372.522[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.372.523[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.107 ms
[0m[34m0.14.372.647[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.372.648[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.372.649[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 40, n_remaining = 24, next token:    13 '.'
[0m[34m0.14.372.649[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.372.649[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.372.649[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.372.650[0m [33mD que    start_loop: processing task, id = 41
[0m[34m0.14.372.650[0m [33mD que    start_loop: update slots
[0m[34m0.14.372.651[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.372.651[0m [33mD que          post: new task, id = 42, front = 0
[0m[34m0.14.372.652[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.372.652[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=13, n_ctx = 224256, n_tokens = 57, truncated = 0
[0m[34m0.14.372.652[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.372.653[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.372.653[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.372.653[0m [33mD set_embeddings: value = 0
[0m[34m0.14.372.662[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 40)
[34m0.14.372.664[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.14.372.734[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.378.051[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.387 ms
[34m0.14.422.169[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.116 ms, logits=44.116 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.422.172[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.519 ms (n_tokens=1)
[34m0.14.422.175[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.422.175[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.422.282[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.422.284[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.14.422.394[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.422.394[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.422.395[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 41, n_remaining = 23, next token:   220 ' '
[0m[34m0.14.422.396[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.422.396[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.422.396[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.422.397[0m [33mD que    start_loop: processing task, id = 42
[0m[34m0.14.422.397[0m [33mD que    start_loop: update slots
[0m[34m0.14.422.397[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.422.398[0m [33mD que          post: new task, id = 43, front = 0
[0m[34m0.14.422.398[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.422.399[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=220, n_ctx = 224256, n_tokens = 58, truncated = 0
[0m[34m0.14.422.399[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.422.399[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.422.399[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.422.400[0m [33mD set_embeddings: value = 0
[0m[34m0.14.422.409[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 41)
[34m0.14.422.411[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.422.482[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.427.808[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.395 ms
[34m0.14.471.852[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.042 ms, logits=44.042 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.471.854[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.454 ms (n_tokens=1)
[34m0.14.471.857[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.471.857[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.471.965[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.471.965[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.107 ms
[0m[34m0.14.472.086[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.472.086[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.472.087[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 42, n_remaining = 22, next token:  2972 ' **'
[0m[34m0.14.472.088[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.472.088[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.472.088[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.472.089[0m [33mD que    start_loop: processing task, id = 43
[0m[34m0.14.472.089[0m [33mD que    start_loop: update slots
[0m[34m0.14.472.089[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.472.090[0m [33mD que          post: new task, id = 44, front = 0
[0m[34m0.14.472.090[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.472.091[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=2972, n_ctx = 224256, n_tokens = 59, truncated = 0
[0m[34m0.14.472.091[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.472.091[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.472.091[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.472.091[0m [33mD set_embeddings: value = 0
[0m[34m0.14.472.101[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 42)
[34m0.14.472.102[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.472.167[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.477.475[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.372 ms
[34m0.14.521.581[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.103 ms, logits=44.103 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.521.583[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.491 ms (n_tokens=1)
[34m0.14.521.586[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.004 ms
[34m0.14.521.586[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.521.695[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.521.696[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.14.521.813[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.521.814[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.521.815[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 43, n_remaining = 21, next token: 27382 'Ident'
[0m[34m0.14.521.815[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.521.815[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.521.815[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.521.816[0m [33mD que    start_loop: processing task, id = 44
[0m[34m0.14.521.816[0m [33mD que    start_loop: update slots
[0m[34m0.14.521.817[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.521.817[0m [33mD que          post: new task, id = 45, front = 0
[0m[34m0.14.521.818[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.521.818[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=27382, n_ctx = 224256, n_tokens = 60, truncated = 0
[0m[34m0.14.521.818[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.521.819[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.521.819[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.521.819[0m [33mD set_embeddings: value = 0
[0m[34m0.14.521.829[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 43)
[34m0.14.521.831[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.14.521.900[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.527.269[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.436 ms
[34m0.14.571.201[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.930 ms, logits=43.930 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.571.203[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.383 ms (n_tokens=1)
[34m0.14.571.207[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.571.208[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.571.314[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.571.314[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.14.571.439[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.571.439[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.571.440[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 44, n_remaining = 20, next token:  1386 'ify'
[0m[34m0.14.571.441[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.571.441[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.571.441[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.571.442[0m [33mD que    start_loop: processing task, id = 45
[0m[34m0.14.571.442[0m [33mD que    start_loop: update slots
[0m[34m0.14.571.442[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.571.443[0m [33mD que          post: new task, id = 46, front = 0
[0m[34m0.14.571.444[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.571.444[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=1386, n_ctx = 224256, n_tokens = 61, truncated = 0
[0m[34m0.14.571.444[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.571.445[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.571.445[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.571.445[0m [33mD set_embeddings: value = 0
[0m[34m0.14.571.456[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 44)
[34m0.14.571.458[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.571.529[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.576.830[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.372 ms
[34m0.14.621.068[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.236 ms, logits=44.236 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.621.070[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.624 ms (n_tokens=1)
[34m0.14.621.073[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.621.074[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.621.180[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.621.180[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.106 ms
[0m[34m0.14.621.329[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.621.330[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.621.331[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 45, n_remaining = 19, next token:  5141 ' Key'
[0m[34m0.14.621.331[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.621.331[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.621.331[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.621.332[0m [33mD que    start_loop: processing task, id = 46
[0m[34m0.14.621.332[0m [33mD que    start_loop: update slots
[0m[34m0.14.621.332[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.621.333[0m [33mD que          post: new task, id = 47, front = 0
[0m[34m0.14.621.334[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.621.334[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=5141, n_ctx = 224256, n_tokens = 62, truncated = 0
[0m[34m0.14.621.334[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.621.335[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.621.335[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.621.335[0m [33mD set_embeddings: value = 0
[0m[34m0.14.621.345[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 45)
[34m0.14.621.347[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.621.416[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.626.793[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.445 ms
[34m0.14.670.752[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.956 ms, logits=43.956 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.670.754[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.418 ms (n_tokens=1)
[34m0.14.670.757[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.670.758[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.670.865[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.670.865[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m0.14.670.967[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.670.967[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.670.968[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 46, n_remaining = 18, next token: 73182 ' Concepts'
[0m[34m0.14.670.968[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.670.969[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.670.969[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.670.970[0m [33mD que    start_loop: processing task, id = 47
[0m[34m0.14.670.970[0m [33mD que    start_loop: update slots
[0m[34m0.14.670.970[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.670.970[0m [33mD que          post: new task, id = 48, front = 0
[0m[34m0.14.670.971[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.670.972[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=73182, n_ctx = 224256, n_tokens = 63, truncated = 0
[0m[34m0.14.670.972[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.670.972[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.670.972[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.670.972[0m [33mD set_embeddings: value = 0
[0m[34m0.14.670.982[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 46)
[34m0.14.671.000[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.018 ms, reused=1
[34m0.14.671.087[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.676.416[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.415 ms
[34m0.14.720.497[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.080 ms, logits=44.080 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.720.499[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.527 ms (n_tokens=1)
[34m0.14.720.503[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.720.503[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.720.613[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.108 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.720.613[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.110 ms
[0m[34m0.14.720.707[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.720.708[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.720.709[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 47, n_remaining = 17, next token:   314 ' of'
[0m[34m0.14.720.709[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.720.709[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.720.709[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.720.710[0m [33mD que    start_loop: processing task, id = 48
[0m[34m0.14.720.710[0m [33mD que    start_loop: update slots
[0m[34m0.14.720.710[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.720.711[0m [33mD que          post: new task, id = 49, front = 0
[0m[34m0.14.720.712[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.720.712[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=314, n_ctx = 224256, n_tokens = 64, truncated = 0
[0m[34m0.14.720.712[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.720.713[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.720.713[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.720.713[0m [33mD set_embeddings: value = 0
[0m[34m0.14.720.722[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 47)
[34m0.14.720.724[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.720.807[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.726.081[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.356 ms
[34m0.14.770.305[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.221 ms, logits=44.221 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.770.307[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.593 ms (n_tokens=1)
[34m0.14.770.311[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.770.311[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.770.431[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.118 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.770.432[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.120 ms
[0m[34m0.14.770.530[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.770.531[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.770.532[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 48, n_remaining = 16, next token: 53456 ' Quantum'
[0m[34m0.14.770.532[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.770.532[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.770.532[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.770.533[0m [33mD que    start_loop: processing task, id = 49
[0m[34m0.14.770.533[0m [33mD que    start_loop: update slots
[0m[34m0.14.770.534[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.770.534[0m [33mD que          post: new task, id = 50, front = 0
[0m[34m0.14.770.535[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.770.535[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=53456, n_ctx = 224256, n_tokens = 65, truncated = 0
[0m[34m0.14.770.535[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.770.535[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.770.536[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.770.536[0m [33mD set_embeddings: value = 0
[0m[34m0.14.770.545[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 48)
[34m0.14.770.547[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.14.770.642[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.775.907[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.359 ms
[34m0.14.820.194[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.286 ms, logits=44.286 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.820.196[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.661 ms (n_tokens=1)
[34m0.14.820.200[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.820.200[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.820.307[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.820.309[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.14.820.426[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.820.426[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.820.427[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 49, n_remaining = 15, next token: 44255 ' Computing'
[0m[34m0.14.820.427[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.820.428[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.820.428[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.820.429[0m [33mD que    start_loop: processing task, id = 50
[0m[34m0.14.820.429[0m [33mD que    start_loop: update slots
[0m[34m0.14.820.429[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.820.429[0m [33mD que          post: new task, id = 51, front = 0
[0m[34m0.14.820.430[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.820.430[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=44255, n_ctx = 224256, n_tokens = 66, truncated = 0
[0m[34m0.14.820.430[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.820.431[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.820.431[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.820.431[0m [33mD set_embeddings: value = 0
[0m[34m0.14.820.440[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 49)
[34m0.14.820.441[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.820.539[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.825.978[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.536 ms
[34m0.14.869.848[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.868 ms, logits=43.868 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.869.850[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.419 ms (n_tokens=1)
[34m0.14.869.854[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.869.854[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.869.961[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.869.962[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.107 ms
[0m[34m0.14.870.084[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.870.084[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.870.085[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 50, n_remaining = 14, next token: 64700 ':**'
[0m[34m0.14.870.086[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.870.086[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.870.086[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.870.087[0m [33mD que    start_loop: processing task, id = 51
[0m[34m0.14.870.087[0m [33mD que    start_loop: update slots
[0m[34m0.14.870.087[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.870.087[0m [33mD que          post: new task, id = 52, front = 0
[0m[34m0.14.870.088[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.870.089[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=64700, n_ctx = 224256, n_tokens = 67, truncated = 0
[0m[34m0.14.870.089[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.870.089[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.870.089[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.870.089[0m [33mD set_embeddings: value = 0
[0m[34m0.14.870.099[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 50)
[34m0.14.870.100[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.870.198[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.875.528[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.427 ms
[34m0.14.919.681[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.150 ms, logits=44.150 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.919.683[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.593 ms (n_tokens=1)
[34m0.14.919.686[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.919.686[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.919.793[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.919.795[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.108 ms
[0m[34m0.14.919.918[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.919.918[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.919.919[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 51, n_remaining = 13, next token:   198 '
'
[0m[34m0.14.919.920[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.919.920[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.919.920[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.919.921[0m [33mD que    start_loop: processing task, id = 52
[0m[34m0.14.919.921[0m [33mD que    start_loop: update slots
[0m[34m0.14.919.921[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.919.921[0m [33mD que          post: new task, id = 53, front = 0
[0m[34m0.14.919.922[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.919.922[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=198, n_ctx = 224256, n_tokens = 68, truncated = 0
[0m[34m0.14.919.923[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.919.923[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.919.923[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.919.923[0m [33mD set_embeddings: value = 0
[0m[34m0.14.919.932[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 51)
[34m0.14.919.934[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.14.920.029[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.925.359[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.425 ms
[34m0.14.969.457[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.096 ms, logits=44.096 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.14.969.459[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.535 ms (n_tokens=1)
[34m0.14.969.462[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.14.969.462[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.14.969.569[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.14.969.570[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.107 ms
[0m[34m0.14.969.673[0m [33mD res          send: sending result for task id = 0
[0m[34m0.14.969.674[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.14.969.674[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 52, n_remaining = 12, next token:   256 '  '
[0m[34m0.14.969.675[0m [33mD srv  update_slots: run slots completed
[0m[34m0.14.969.675[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.14.969.675[0m [33mD que    start_loop: processing new tasks
[0m[34m0.14.969.676[0m [33mD que    start_loop: processing task, id = 53
[0m[34m0.14.969.676[0m [33mD que    start_loop: update slots
[0m[34m0.14.969.676[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.14.969.676[0m [33mD que          post: new task, id = 54, front = 0
[0m[34m0.14.969.677[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.14.969.677[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=256, n_ctx = 224256, n_tokens = 69, truncated = 0
[0m[34m0.14.969.678[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.14.969.678[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.14.969.678[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.14.969.678[0m [33mD set_embeddings: value = 0
[0m[34m0.14.969.690[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 52)
[34m0.14.969.692[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.14.969.791[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.14.975.099[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.406 ms
[34m0.15.019.263[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.162 ms, logits=44.162 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.019.265[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.586 ms (n_tokens=1)
[34m0.15.019.268[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.019.268[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.019.375[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.019.376[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.15.019.494[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.019.498[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.019.499[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 53, n_remaining = 11, next token:   471 ' -'
[0m[34m0.15.019.499[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.019.499[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.019.499[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.019.500[0m [33mD que    start_loop: processing task, id = 54
[0m[34m0.15.019.500[0m [33mD que    start_loop: update slots
[0m[34m0.15.019.501[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.019.501[0m [33mD que          post: new task, id = 55, front = 0
[0m[34m0.15.019.502[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.019.502[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=471, n_ctx = 224256, n_tokens = 70, truncated = 0
[0m[34m0.15.019.502[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.019.503[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.019.503[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.019.503[0m [33mD set_embeddings: value = 0
[0m[34m0.15.019.512[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 53)
[34m0.15.019.514[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.15.019.616[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.025.002[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.488 ms
[34m0.15.069.030[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.026 ms, logits=44.026 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.069.032[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.528 ms (n_tokens=1)
[34m0.15.069.036[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.069.036[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.069.144[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.106 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.069.147[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.110 ms
[0m[34m0.15.069.246[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.069.247[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.069.248[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 54, n_remaining = 10, next token: 37539 ' Uses'
[0m[34m0.15.069.248[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.069.248[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.069.248[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.069.249[0m [33mD que    start_loop: processing task, id = 55
[0m[34m0.15.069.250[0m [33mD que    start_loop: update slots
[0m[34m0.15.069.250[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.069.250[0m [33mD que          post: new task, id = 56, front = 0
[0m[34m0.15.069.251[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.069.251[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=37539, n_ctx = 224256, n_tokens = 71, truncated = 0
[0m[34m0.15.069.252[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.069.252[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.069.252[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.069.252[0m [33mD set_embeddings: value = 0
[0m[34m0.15.069.266[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 54)
[34m0.15.069.268[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.15.069.377[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.074.755[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.486 ms
[34m0.15.119.002[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.245 ms, logits=44.245 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.119.004[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.752 ms (n_tokens=1)
[34m0.15.119.008[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.004 ms
[34m0.15.119.009[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.119.116[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.119.117[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.107 ms
[0m[34m0.15.119.255[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.119.255[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.119.256[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 55, n_remaining = 9, next token: 29144 ' quantum'
[0m[34m0.15.119.256[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.119.257[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.119.257[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.119.258[0m [33mD que    start_loop: processing task, id = 56
[0m[34m0.15.119.258[0m [33mD que    start_loop: update slots
[0m[34m0.15.119.258[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.119.258[0m [33mD que          post: new task, id = 57, front = 0
[0m[34m0.15.119.259[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.001 ms
[34m0.15.119.260[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=29144, n_ctx = 224256, n_tokens = 72, truncated = 0
[0m[34m0.15.119.260[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.119.260[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.119.260[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.119.260[0m [33mD set_embeddings: value = 0
[0m[34m0.15.119.270[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 55)
[34m0.15.119.272[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.15.119.372[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.124.708[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.435 ms
[34m0.15.168.811[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.101 ms, logits=44.101 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.168.813[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.552 ms (n_tokens=1)
[34m0.15.168.816[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.168.817[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.168.923[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.168.924[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.15.169.058[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.169.058[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.169.059[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 56, n_remaining = 8, next token: 28079 ' mechanics'
[0m[34m0.15.169.060[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.169.060[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.169.060[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.169.061[0m [33mD que    start_loop: processing task, id = 57
[0m[34m0.15.169.061[0m [33mD que    start_loop: update slots
[0m[34m0.15.169.061[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.169.062[0m [33mD que          post: new task, id = 58, front = 0
[0m[34m0.15.169.062[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.169.063[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=28079, n_ctx = 224256, n_tokens = 73, truncated = 0
[0m[34m0.15.169.063[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.169.063[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.169.063[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.169.064[0m [33mD set_embeddings: value = 0
[0m[34m0.15.169.073[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 56)
[34m0.15.169.075[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.15.169.177[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.174.449[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.374 ms
[34m0.15.218.734[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.284 ms, logits=44.284 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.218.736[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.672 ms (n_tokens=1)
[34m0.15.218.740[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.218.740[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.218.847[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.218.848[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.15.219.002[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.219.002[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.219.003[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 57, n_remaining = 7, next token: 15694 ' principles'
[0m[34m0.15.219.003[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.219.004[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.219.004[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.219.005[0m [33mD que    start_loop: processing task, id = 58
[0m[34m0.15.219.005[0m [33mD que    start_loop: update slots
[0m[34m0.15.219.005[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.219.006[0m [33mD que          post: new task, id = 59, front = 0
[0m[34m0.15.219.006[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.219.007[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=15694, n_ctx = 224256, n_tokens = 74, truncated = 0
[0m[34m0.15.219.007[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.219.007[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.219.007[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.219.007[0m [33mD set_embeddings: value = 0
[0m[34m0.15.219.017[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 57)
[34m0.15.219.019[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.15.219.174[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.224.570[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.551 ms
[34m0.15.268.650[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.078 ms, logits=44.077 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.268.652[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.644 ms (n_tokens=1)
[34m0.15.268.656[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.268.656[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.268.763[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.105 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.268.763[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.15.268.869[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.268.870[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.268.871[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 58, n_remaining = 6, next token:   318 ' ('
[0m[34m0.15.268.872[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.268.876[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.268.877[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.268.878[0m [33mD que    start_loop: processing task, id = 59
[0m[34m0.15.268.878[0m [33mD que    start_loop: update slots
[0m[34m0.15.268.879[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.268.879[0m [33mD que          post: new task, id = 60, front = 0
[0m[34m0.15.268.881[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.268.881[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=318, n_ctx = 224256, n_tokens = 75, truncated = 0
[0m[34m0.15.268.882[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.268.882[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.268.882[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.268.882[0m [33mD set_embeddings: value = 0
[0m[34m0.15.268.895[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 58)
[34m0.15.268.897[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.15.268.999[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.274.342[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.444 ms
[34m0.15.318.502[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.158 ms, logits=44.157 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.318.505[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.622 ms (n_tokens=1)
[34m0.15.318.509[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.318.509[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.318.620[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.108 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.318.622[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.112 ms
[0m[34m0.15.318.748[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.318.749[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.318.753[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 59, n_remaining = 5, next token:  9241 'super'
[0m[34m0.15.318.754[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.318.754[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.318.754[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.318.755[0m [33mD que    start_loop: processing task, id = 60
[0m[34m0.15.318.755[0m [33mD que    start_loop: update slots
[0m[34m0.15.318.755[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.318.756[0m [33mD que          post: new task, id = 61, front = 0
[0m[34m0.15.318.756[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.318.757[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=9241, n_ctx = 224256, n_tokens = 76, truncated = 0
[0m[34m0.15.318.757[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.318.757[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.318.758[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.318.758[0m [33mD set_embeddings: value = 0
[0m[34m0.15.318.768[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 59)
[34m0.15.318.770[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.15.318.878[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.324.190[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.419 ms
[34m0.15.368.215[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.022 ms, logits=44.022 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.368.218[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.460 ms (n_tokens=1)
[34m0.15.368.221[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.368.221[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.368.333[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.110 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.368.334[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.111 ms
[0m[34m0.15.368.436[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.368.436[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.368.437[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 60, n_remaining = 4, next token:  3374 'position'
[0m[34m0.15.368.437[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.368.438[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.368.438[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.368.439[0m [33mD que    start_loop: processing task, id = 61
[0m[34m0.15.368.439[0m [33mD que    start_loop: update slots
[0m[34m0.15.368.439[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.368.443[0m [33mD que          post: new task, id = 62, front = 0
[0m[34m0.15.368.444[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.368.444[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=3374, n_ctx = 224256, n_tokens = 77, truncated = 0
[0m[34m0.15.368.445[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.368.445[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.368.445[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.368.445[0m [33mD set_embeddings: value = 0
[0m[34m0.15.368.455[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 60)
[34m0.15.368.457[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.002 ms, reused=1
[34m0.15.368.555[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.373.901[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.443 ms
[34m0.15.417.871[0m [32mI [0m[MTP-DIAG] decode D2H: total=43.967 ms, logits=43.967 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.417.873[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.427 ms (n_tokens=1)
[34m0.15.417.876[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.004 ms
[34m0.15.417.877[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.417.983[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.417.983[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.106 ms
[0m[34m0.15.418.077[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.418.078[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.418.080[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 61, n_remaining = 3, next token:    11 ','
[0m[34m0.15.418.080[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.418.081[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.418.081[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.418.082[0m [33mD que    start_loop: processing task, id = 62
[0m[34m0.15.418.082[0m [33mD que    start_loop: update slots
[0m[34m0.15.418.082[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.418.083[0m [33mD que          post: new task, id = 63, front = 0
[0m[34m0.15.418.083[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.418.084[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=11, n_ctx = 224256, n_tokens = 78, truncated = 0
[0m[34m0.15.418.084[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.418.084[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.418.084[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.418.085[0m [33mD set_embeddings: value = 0
[0m[34m0.15.418.095[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 61)
[34m0.15.418.097[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.003 ms, reused=1
[34m0.15.418.210[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.423.571[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.473 ms
[34m0.15.467.773[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.199 ms, logits=44.199 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.467.775[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.690 ms (n_tokens=1)
[34m0.15.467.779[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.467.779[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.467.886[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.104 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.467.886[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.106 ms
[0m[34m0.15.467.993[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.467.994[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.467.995[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 62, n_remaining = 2, next token:  1157 ' ent'
[0m[34m0.15.467.995[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.467.995[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.467.995[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.467.999[0m [33mD que    start_loop: processing task, id = 63
[0m[34m0.15.468.000[0m [33mD que    start_loop: update slots
[0m[34m0.15.468.000[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.468.000[0m [33mD que          post: new task, id = 64, front = 0
[0m[34m0.15.468.001[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.468.002[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=1157, n_ctx = 224256, n_tokens = 79, truncated = 0
[0m[34m0.15.468.002[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.468.002[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.468.003[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.468.003[0m [33mD set_embeddings: value = 0
[0m[34m0.15.468.013[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 62)
[34m0.15.468.015[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.001 ms, reused=1
[34m0.15.468.122[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.473.507[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.491 ms
[34m0.15.517.528[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.018 ms, logits=44.018 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.517.530[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.527 ms (n_tokens=1)
[34m0.15.517.534[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.517.534[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.517.646[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.109 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.517.646[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.001 ms, set_logits=0.111 ms
[0m[34m0.15.517.757[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.517.758[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.517.759[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 63, n_remaining = 1, next token:   512 'ang'
[0m[34m0.15.517.759[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.517.759[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.517.759[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.517.760[0m [33mD que    start_loop: processing task, id = 64
[0m[34m0.15.517.761[0m [33mD que    start_loop: update slots
[0m[34m0.15.517.761[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.15.517.763[0m [33mD que          post: new task, id = 65, front = 0
[0m[34m0.15.517.765[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_draft: 0.000 ms
[34m0.15.517.766[0m [33mD slot update_batch: id  0 | task 0 | slot decode token, id=512, n_ctx = 224256, n_tokens = 80, truncated = 0
[0m[34m0.15.517.766[0m [33mD srv  update_slots: decoding batch, n_tokens = 1
[0m[34m0.15.517.766[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.15.517.767[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.15.517.767[0m [33mD set_embeddings: value = 0
[0m[34m0.15.517.780[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph REUSED (total reused so far: 63)
[34m0.15.517.796[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph set inputs time: 0.015 ms, reused=1
[34m0.15.517.894[0m [32mI [0mcheck_graph_compatibility: disabling SYCL graphs due to unsupported node type CONCAT
[34m0.15.523.276[0m [32mI [0m[MTP-DIAG] [ctx_tgt] graph compute time: 5.479 ms
[34m0.15.567.353[0m [32mI [0m[MTP-DIAG] decode D2H: total=44.068 ms, logits=44.068 ms (1 outputs x 248320 vocab), pre_norm=0.000 ms
[34m0.15.567.355[0m [32mI [0msrv  update_slots: [MTP-DIAG] llama_decode(ctx_tgt): 49.588 ms (n_tokens=1)
[34m0.15.567.359[0m [32mI [0msrv  update_slots: [MTP-DIAG] explicit llama_synchronize(ctx_tgt) before MTP process: 0.003 ms
[34m0.15.567.359[0m [32mI [0msrv  update_slots: [MTP-DIAG] common_speculative_process: 0.000 ms
[34m0.15.567.470[0m [33mD [MTP-DIAG] set_logits[idx=0]: 0.109 ms, path=FULL_VOCAB, n_vocab=248320
[0m[34m0.15.567.471[0m [33mD [MTP-DIAG] common_sampler_sample[idx=0]: synchronize=0.000 ms, set_logits=0.111 ms
[0m[34m0.15.567.573[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.567.573[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.567.574[0m [33mD slot process_toke: id  0 | task 0 | stopped by limit, n_decoded = 64, n_predict = 64
[0m[34m0.15.567.578[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 64, n_remaining = 0, next token:   954 'lement'
[0m[34m0.15.567.581[0m [32mI [0mslot print_timing: id  0 | task 0 | prompt eval time =     932.89 ms /    18 tokens (   51.83 ms per token,    19.29 tokens per second)
[34m0.15.567.581[0m [32mI [0mslot print_timing: id  0 | task 0 |        eval time =    3478.68 ms /    64 tokens (   54.35 ms per token,    18.40 tokens per second)
[34m0.15.567.582[0m [32mI [0mslot print_timing: id  0 | task 0 |       total time =    4411.57 ms /    82 tokens
[34m0.15.567.583[0m [32mI [0mslot print_timing: id  0 | task 0 |    graphs reused =         63
[34m0.15.567.593[0m [33mD res          send: sending result for task id = 0
[0m[34m0.15.567.594[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.15.567.595[0m [32mI [0mslot      release: id  0 | task 0 | stop processing: n_tokens = 81, truncated = 0
[34m0.15.567.595[0m [33mD slot        reset: id  0 | task 0 | 
[0m[34m0.15.567.597[0m [33mD srv  update_slots: run slots completed
[0m[34m0.15.567.597[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.567.597[0m [33mD que    start_loop: processing new tasks
[0m[34m0.15.567.598[0m [33mD que    start_loop: processing task, id = 65
[0m[34m0.15.567.598[0m [33mD que    start_loop: update slots
[0m[34m0.15.567.598[0m [32mI [0msrv  update_slots: all slots are idle
[34m0.15.567.599[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.15.567.717[0m [33mD Parsed message: {"role":"assistant","content":"","reasoning_content":"Here's a thinking process:\n\n1.  **Analyze User Input:**\n   - **Topic:** Quantum computing\n   - **Constraint:** Explain it in exactly one sentence.\n\n2.  **Identify Key Concepts of Quantum Computing:**\n   - Uses quantum mechanics principles (superposition, entanglement"}
[0m[34m0.15.567.725[0m [33mD res  remove_waiti: remove task 0 from waiting list. current waiting = 1 (before remove)
[0m[34m0.15.567.726[0m [33mD srv          stop: all tasks already finished, no need to cancel
[0m[34m0.18.159.543[0m [33mD que    start_loop: processing new tasks
[0m[34m0.18.159.551[0m [33mD que    start_loop: terminate
[0m