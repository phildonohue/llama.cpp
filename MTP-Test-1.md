[34m0.00.226.292[0m [32mI [0msrv    load_model: loading model '/home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf'
[34m0.00.226.348[0m [32mI [0mcommon_init_result: fitting params to device memory ...
[34m0.00.226.348[0m [32mI [0mcommon_init_result: (for bugs during this step try to reproduce them with -fit off, or provide --verbose logs if the bug only occurs with -fit on)
[34m0.00.226.359[0m [32mI [0mcommon_params_fit_impl: getting device memory data for initial parameters:
[34m0.00.284.529[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.284.575[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.284.582[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.284.582[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.284.583[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.284.587[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.284.588[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.284.588[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.284.588[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.284.588[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.284.589[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.284.589[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.284.590[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.284.590[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.284.591[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.284.591[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.284.591[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.284.592[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.284.602[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.284.602[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.284.603[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.284.603[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.284.604[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.284.604[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.284.604[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.284.605[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.284.606[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.284.607[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.284.607[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.284.607[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.284.607[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.284.608[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.284.608[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.284.608[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.284.608[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.284.608[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.284.609[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.284.609[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.284.609[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.284.609[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.302.104[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.306.582[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.323.326[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.323.328[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.323.328[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.323.328[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.323.329[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.323.330[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.323.331[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.323.331[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.323.331[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.323.332[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.323.332[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.323.332[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.323.335[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.323.335[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.323.335[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.323.335[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.323.335[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.323.337[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.323.339[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.323.341[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.323.634[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32572 MiB free
[34m0.00.401.354[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.417.522[0m [32mI [0mload: 0 unused tokens
[34m0.00.417.533[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.417.533[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.417.533[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.417.533[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.417.534[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.417.534[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.417.534[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.417.535[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.417.535[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.417.535[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.417.777[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.418.994[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.419.075[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.419.251[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.421.545[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.421.911[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.425.380[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.430.186[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.431.463[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.432.433[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.433.167[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.434.116[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.443.567[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.443.568[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.443.569[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.443.569[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.443.569[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.443.570[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.444.018[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.491.551[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.491.563[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.491.563[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.491.563[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.491.563[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.491.563[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.491.564[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.491.564[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.491.569[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.491.571[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.491.571[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.491.571[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.491.572[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.491.572[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.491.572[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.491.573[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.491.574[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.491.576[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.491.576[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.491.577[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.491.578[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.491.578[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.491.578[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.491.578[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.491.578[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.491.579[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.491.579[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.491.579[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.491.580[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.491.580[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.491.580[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.491.580[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.491.580[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.491.581[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.491.581[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.491.582[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.491.582[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.491.582[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.491.582[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.491.582[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.491.583[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.491.583[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.491.583[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.491.583[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.491.583[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.491.583[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.491.583[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.491.584[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.491.584[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.491.585[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.491.585[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.491.586[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.491.586[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.491.586[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.491.586[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.491.586[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.491.586[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.491.587[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.491.587[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.491.587[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.491.587[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.491.587[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.491.587[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.491.587[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.491.587[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.491.588[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.491.588[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.491.588[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.491.588[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.491.588[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.491.684[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.684[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.684[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.684[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.684[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.684[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.684[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.685[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.685[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.685[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.685[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.685[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.685[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.685[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.686[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.686[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.686[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.686[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.686[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.686[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.686[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.686[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.686[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.687[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.687[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.687[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.687[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.687[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.687[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.687[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.687[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.688[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.688[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.688[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.688[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.689[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.689[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.689[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.689[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.689[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.689[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.689[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.690[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.690[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.690[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.690[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.690[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.690[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.690[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.690[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.690[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.691[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.691[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.691[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.691[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.691[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.691[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.691[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.691[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.691[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.692[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.692[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.692[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.692[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.692[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.491.692[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.494.798[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.494.813[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.494.819[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.494.823[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.494.827[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.494.831[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.494.835[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.494.844[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.494.848[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.494.852[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.494.855[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.494.858[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.494.861[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.494.865[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.494.869[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.494.872[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.494.875[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.494.879[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.494.882[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.494.886[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.494.889[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.494.892[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.494.896[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.494.898[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.494.901[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.494.905[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.494.908[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.494.912[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.494.914[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.494.918[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.494.931[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.494.935[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.494.939[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.494.942[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.494.945[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.494.949[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.494.953[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.494.956[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.494.960[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.494.963[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.494.965[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.494.968[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.494.971[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.494.973[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.494.976[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.494.979[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.494.982[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.494.987[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.494.990[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.494.992[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.494.998[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.495.001[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.495.003[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.495.006[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.495.009[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.495.011[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.495.014[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.495.017[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.495.020[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.495.023[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.495.026[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.495.029[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.495.031[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.495.034[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.495.036[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.495.039[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.495.041[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.495.044[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.495.046[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.495.050[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.495.052[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.495.055[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.495.058[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.495.061[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.495.064[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.495.066[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.495.069[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.495.071[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.495.074[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.495.077[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.495.082[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.495.084[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.495.087[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.495.089[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.495.092[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.495.095[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.495.097[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.495.100[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.495.103[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.495.105[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.495.108[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.495.111[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.495.114[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.495.117[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.495.119[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.495.122[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.495.125[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.495.127[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.495.130[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.495.133[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.495.136[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.495.139[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.495.142[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.495.148[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.495.151[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.495.154[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.495.156[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.495.159[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.495.161[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.495.164[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.495.166[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.495.169[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.495.172[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.495.174[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.495.178[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.495.180[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.495.183[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.495.185[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.495.188[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.495.191[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.495.193[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.495.195[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.495.198[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.495.201[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.495.204[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.495.207[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.495.210[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.495.213[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.495.215[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.495.218[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.495.220[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.495.223[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.495.225[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.495.228[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.495.230[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.495.233[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.495.236[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.495.239[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.495.242[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.495.245[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.495.247[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.495.250[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.495.253[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.495.256[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.495.259[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.495.262[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.495.264[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.495.268[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.495.271[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.495.273[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.495.276[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.495.279[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.495.282[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.495.286[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.495.289[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.495.291[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.495.297[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.495.300[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.495.304[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.495.307[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.495.309[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.495.312[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.495.315[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.495.318[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.495.320[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.495.323[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.495.326[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.495.329[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.495.331[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.495.335[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.495.337[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.495.340[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.495.343[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.495.345[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.495.348[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.495.351[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.495.353[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.495.356[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.495.359[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.495.362[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.495.366[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.495.368[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.495.371[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.495.373[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.495.376[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.495.379[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.495.381[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.495.384[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.495.386[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.495.389[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.495.392[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.495.395[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.495.398[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.495.401[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.495.404[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.495.406[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.495.409[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.495.412[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.495.414[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.495.417[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.495.419[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.495.422[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.495.425[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.495.428[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.495.431[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.495.434[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.495.437[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.495.440[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.495.443[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.495.448[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.495.451[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.495.454[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.495.456[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.495.459[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.495.462[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.495.465[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.495.468[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.495.470[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.495.473[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.495.476[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.495.479[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.495.481[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.495.484[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.495.487[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.495.489[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.495.493[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.495.495[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.495.498[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.495.500[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.495.503[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.495.506[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.495.509[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.495.511[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.495.514[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.495.517[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.495.519[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.495.523[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.495.525[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.495.528[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.495.530[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.495.533[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.495.535[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.495.538[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.495.540[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.495.549[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.495.555[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.495.559[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.495.565[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.495.570[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.495.572[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.495.575[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.495.578[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.495.580[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.495.583[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.495.586[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.495.588[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.495.591[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.495.593[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.495.597[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.495.601[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.495.604[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.495.606[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.495.612[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.495.614[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.495.617[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.495.620[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.495.622[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.495.625[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.495.627[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.495.630[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.495.633[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.495.636[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.495.639[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.495.641[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.495.644[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.495.646[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.495.649[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.495.652[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.495.654[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.495.657[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.495.659[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.495.663[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.495.665[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.495.668[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.495.671[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.495.674[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.495.676[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.495.679[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.495.681[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.495.684[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.495.687[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.495.689[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.495.693[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.495.695[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.495.698[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.495.700[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.495.703[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.495.706[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.495.708[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.495.711[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.495.714[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.495.716[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.495.719[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.495.722[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.495.725[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.495.727[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.495.730[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.495.733[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.495.735[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.495.738[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.495.740[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.495.743[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.495.747[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.495.749[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.495.753[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.495.759[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.495.761[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.495.764[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.495.767[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.495.769[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.495.772[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.495.774[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.495.777[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.495.779[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.495.782[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.495.786[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.495.788[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.495.791[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.495.793[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.495.796[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.495.799[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.495.801[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.495.804[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.495.806[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.495.809[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.495.811[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.495.815[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.495.817[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.495.820[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.495.823[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.495.825[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.495.828[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.495.830[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.495.833[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.495.835[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.495.838[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.495.840[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.495.843[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.495.846[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.495.849[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.495.852[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.495.854[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.495.857[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.495.860[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.495.862[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.495.865[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.495.868[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.495.870[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.495.873[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.495.876[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.495.879[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.495.882[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.495.884[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.495.887[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.495.889[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.495.893[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.495.896[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.495.898[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.495.904[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.495.907[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.495.911[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.495.913[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.495.916[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.495.919[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.495.921[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.495.924[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.495.926[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.495.929[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.495.932[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.495.935[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.495.938[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.495.941[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.495.944[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.495.947[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.495.949[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.495.952[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.495.955[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.495.957[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.495.960[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.495.963[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.495.966[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.495.968[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.495.973[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.495.975[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.495.978[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.495.981[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.495.983[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.495.986[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.495.989[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.495.991[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.495.994[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.495.997[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.495.999[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.496.004[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.496.007[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.496.009[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.496.012[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.496.015[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.496.018[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.496.020[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.496.023[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.496.025[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.496.028[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.496.031[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.496.035[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.496.037[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.496.040[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.496.043[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.496.047[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.496.050[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.496.053[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.496.059[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.496.061[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.496.064[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.496.067[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.496.072[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.496.075[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.496.078[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.496.081[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.496.084[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.496.087[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.496.089[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.496.092[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.496.095[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.496.097[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.496.100[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.496.104[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.496.107[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.496.109[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.496.112[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.496.115[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.496.118[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.496.121[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.496.123[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.496.126[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.496.129[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.496.132[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.496.135[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.496.138[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.496.141[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.496.144[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.496.147[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.496.149[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.496.152[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.496.155[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.496.157[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.496.160[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.496.163[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.496.166[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.496.170[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.496.173[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.496.175[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.496.178[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.496.181[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.496.184[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.496.186[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.496.189[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.496.192[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.496.195[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.496.197[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.496.201[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.496.205[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.496.208[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.496.211[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.496.216[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.496.219[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.496.222[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.496.225[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.496.228[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.496.230[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.496.233[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.496.237[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.496.239[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.496.242[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.496.245[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.496.248[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.496.250[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.496.253[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.496.256[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.496.258[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.496.261[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.496.264[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.496.267[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.496.270[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.496.273[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.496.276[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.496.279[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.496.281[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.496.284[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.496.287[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.496.290[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.496.292[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.496.295[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.496.299[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.496.302[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.496.304[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.496.307[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.496.310[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.496.313[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.496.316[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.496.319[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.496.321[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.496.324[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.496.327[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.496.331[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.496.334[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.496.336[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.496.339[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.496.342[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.496.345[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.496.348[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.496.350[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.496.353[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.496.356[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.496.360[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.496.363[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.496.367[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.496.374[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.496.377[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.496.380[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.496.383[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.496.385[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.496.388[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.496.391[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.496.394[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.496.397[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.496.400[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.496.405[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.496.407[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.496.410[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.496.413[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.496.416[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.496.419[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.496.421[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.496.424[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.496.427[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.496.430[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.496.433[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.496.437[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.496.439[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.496.442[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.496.445[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.496.448[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.496.451[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.496.454[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.496.457[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.496.459[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.496.462[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.496.465[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.496.469[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.496.472[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.496.475[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.496.478[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.496.481[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.496.484[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.496.486[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.496.489[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.496.492[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.496.495[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.496.498[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.496.502[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.496.505[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.496.508[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.496.511[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.496.513[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.496.517[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.496.520[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.496.524[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.496.527[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.496.530[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.496.536[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.496.540[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.496.549[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.496.552[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.496.555[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.496.557[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.496.560[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.496.564[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.496.566[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.496.569[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.496.572[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.496.575[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.496.579[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.496.582[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.496.585[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.496.588[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.496.591[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.496.593[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.496.596[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.496.599[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.496.602[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.496.605[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.496.608[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.496.612[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.496.615[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.496.618[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.496.621[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.496.624[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.496.627[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.496.630[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.496.632[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.496.635[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.496.638[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.496.641[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.496.644[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.496.648[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.496.651[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.496.654[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.496.656[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.496.659[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.496.662[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.496.665[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.496.668[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.496.671[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.496.674[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.496.677[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.496.680[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.496.683[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.496.686[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.496.689[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.496.693[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.496.696[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.496.699[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.496.705[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.496.708[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.496.711[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.496.714[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.496.718[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.496.720[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.496.724[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.496.727[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.496.730[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.496.733[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.496.736[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.496.739[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.496.742[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.496.744[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.496.747[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.496.751[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.496.754[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.496.757[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.496.760[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.496.763[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.496.766[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.496.768[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.496.771[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.496.774[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.496.777[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.496.780[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.496.784[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.496.787[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.496.790[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.496.793[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.496.796[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.496.798[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.496.801[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.496.804[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.496.807[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.496.810[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.496.813[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.496.817[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.496.820[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.496.822[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.496.825[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.496.828[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.496.831[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.496.834[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.496.837[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.496.839[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.496.842[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.496.845[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.496.849[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.496.852[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.496.857[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.496.860[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.496.863[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.496.869[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.496.872[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.496.875[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.496.877[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.496.880[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.496.883[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.496.887[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.496.891[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.496.894[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.496.897[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.496.899[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.496.902[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.496.905[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.496.908[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.496.911[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.496.914[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.496.917[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.496.920[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.496.924[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.496.926[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.496.929[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.496.932[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.496.936[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.496.939[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.496.942[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.496.945[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.496.948[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.496.951[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.496.954[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.496.958[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.496.961[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.496.964[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.496.967[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.496.970[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.496.973[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.496.976[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.496.979[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.496.982[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.496.985[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.496.988[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.496.993[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.496.996[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.496.999[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.497.002[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.497.005[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.497.008[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.497.011[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.497.014[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.497.017[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.497.020[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.497.025[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.497.029[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.497.032[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.497.038[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.497.041[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.497.045[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.497.048[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.497.050[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.497.053[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.497.057[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.497.060[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.497.063[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.497.067[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.497.070[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.497.073[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.497.076[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.497.079[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.497.082[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.497.085[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.497.088[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.497.091[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.497.094[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.497.097[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.497.101[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.497.104[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.497.107[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.497.110[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.497.114[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.497.117[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.497.120[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.497.123[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.497.126[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.497.129[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.497.132[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.497.137[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.497.140[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.497.143[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.497.146[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.497.149[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.497.152[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.497.155[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.497.159[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.497.161[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.497.164[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.497.167[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.497.170[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.497.175[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.497.178[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.497.181[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.497.184[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.497.187[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.497.190[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.497.193[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.497.197[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.497.200[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.497.203[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.497.210[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.497.214[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.497.217[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.497.220[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.497.224[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.497.227[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.497.230[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.497.233[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.497.236[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.497.239[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.497.242[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.497.245[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.497.249[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.497.252[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.497.255[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.497.258[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.497.261[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.497.264[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.497.267[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.497.270[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.497.273[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.497.277[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.497.280[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.497.284[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.497.287[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.497.290[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.497.293[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.497.297[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.497.300[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.497.303[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.497.306[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.497.309[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.497.312[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.497.315[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.497.319[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.497.323[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.497.326[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.497.330[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.497.333[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.497.337[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.497.340[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.497.343[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.497.346[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.497.349[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.497.352[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.497.356[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.497.359[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.497.363[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.497.366[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.497.370[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.497.374[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.497.378[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.497.381[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.497.388[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.497.392[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.497.395[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.497.400[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.497.403[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.497.406[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.497.410[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.497.414[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.497.419[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.497.422[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.497.426[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.497.434[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.497.437[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.497.441[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.497.445[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.497.449[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.497.452[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.497.457[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.497.460[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.497.464[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.497.471[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.498.542[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.498.648[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.498.649[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.498.649[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.498.651[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.498.652[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.501.771[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.501.773[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.501.773[0m [32mI [0mllama_context: n_ctx         = 262144
[34m0.00.501.773[0m [32mI [0mllama_context: n_ctx_seq     = 262144
[34m0.00.501.773[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.501.773[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.501.773[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.501.774[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.501.774[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.501.776[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.501.776[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.501.776[0m [32mI [0mllama_context: n_rs_seq      = 4
[34m0.00.501.780[0m [32mI [0mBuild with Macros:
[34m0.00.501.780[0m [32mI [0m  GGML_SYCL_FORCE_MMQ: no
[34m0.00.501.780[0m [32mI [0m  GGML_SYCL_F16: yes
[34m0.00.501.780[0m [32mI [0m  GGML_SYCL_GRAPH: yes
[34m0.00.501.780[0m [32mI [0m  GGML_SYCL_DNNL: yes
[34m0.00.501.780[0m [32mI [0m  GGML_SYCL_SUPPORT_LEVEL_ZERO: yes
[34m0.00.501.780[0m [32mI [0mRunning with Environment Variables:
[34m0.00.501.780[0m [32mI [0m  GGML_SYCL_DEBUG: 0
[34m0.00.501.780[0m [32mI [0m  GGML_SYCL_DISABLE_OPT: 0
[34m0.00.501.781[0m [32mI [0m  GGML_SYCL_DISABLE_GRAPH: 1
[34m0.00.501.781[0m [32mI [0m  GGML_SYCL_ENABLE_LEVEL_ZERO: 1
[34m0.00.501.781[0m [32mI [0m  GGML_SYCL_DISABLE_DNN: 0
[34m0.00.501.781[0m [32mI [0m  GGML_SYCL_PRIORITIZE_DMMV: 0
[34m0.00.501.781[0m [32mI [0m  GGML_SYCL_USE_ASYNC_MEM_OP: 1
[34m0.00.501.781[0m [32mI [0m  GGML_SYCL_ENABLE_FLASH_ATTN: 1
[34m0.00.501.783[0m [32mI [0mFound 1 SYCL devices:
[34m0.00.501.783[0m [32mI [0m|  |                   |                                       |       |Max    |        |Max  |Global |                     |
[34m0.00.501.783[0m [32mI [0m|  |                   |                                       |       |compute|Max work|sub  |mem    |                     |
[34m0.00.501.783[0m [32mI [0m|ID|        Device Type|                                   Name|Version|units  |group   |group|size   |       Driver version|
[34m0.00.501.783[0m [32mI [0m|--|-------------------|---------------------------------------|-------|-------|--------|-----|-------|---------------------|
[34m0.00.501.823[0m [32mI [0m| 0| [level_zero:gpu:0]|                Intel Graphics [0xe223]|   20.2|    256|    1024|   32| 34242M|         1.15.37833+4|
[34m0.00.501.823[0m [32mI [0mSYCL Optimization Feature:
[34m0.00.501.823[0m [32mI [0m|ID|        Device Type|Reorder|
[34m0.00.501.823[0m [32mI [0m|--|-------------------|-------|
[34m0.00.501.826[0m [32mI [0m| 0| [level_zero:gpu:0]|      Y|
[34m0.00.501.833[0m [33mD set_abort_callback: call
[0m[34m0.00.501.890[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.504.983[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.504.984[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.504.984[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.504.986[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.504.992[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.504.992[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.504.992[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.504.992[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.504.993[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.504.993[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.504.993[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.504.994[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.504.994[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.504.994[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.504.994[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.504.995[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.504.996[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.504.996[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.504.996[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.504.996[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.504.997[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.504.997[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.504.997[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.504.997[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.504.998[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.504.998[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.504.998[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.504.998[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.504.998[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.504.998[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.504.998[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.504.999[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.504.999[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.504.999[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.504.999[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.504.999[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.505.000[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.505.000[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.505.001[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.505.001[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.505.001[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.505.001[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.505.001[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.505.001[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.505.002[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.505.002[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.505.002[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.505.002[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.505.002[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.505.002[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.505.003[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.505.003[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.505.003[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.505.003[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.505.003[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.505.003[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.505.005[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.505.005[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.505.005[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.505.005[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.505.006[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.505.006[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.505.006[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.505.006[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.505.007[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.505.008[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.505.010[0m [32mI [0mllama_kv_cache: size = 16384.00 MiB (262144 cells,  16 layers,  1/1 seqs), K (f16): 8192.00 MiB, V (f16): 8192.00 MiB
[34m0.00.505.011[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.505.011[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.505.013[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.505.016[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.505.016[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.505.016[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.505.017[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.505.017[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.505.017[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.505.017[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.505.017[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.505.018[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.505.018[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.505.018[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.505.019[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.505.019[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.505.019[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.505.019[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.505.019[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.505.020[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.505.020[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.505.020[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.505.020[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.505.020[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.505.021[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.505.021[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.505.021[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.505.021[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.505.021[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.505.022[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.505.022[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.505.022[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.505.022[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.505.022[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.505.022[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.505.023[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.505.023[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.505.023[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.505.023[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.505.023[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.505.024[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.505.024[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.505.024[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.505.024[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.505.024[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.505.025[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.505.025[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.505.025[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.505.025[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.505.025[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.505.025[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.505.026[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.505.026[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.505.026[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.505.026[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.505.026[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.505.027[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.505.027[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.505.027[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.505.027[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.505.027[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.505.028[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.505.028[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.505.028[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.505.028[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.505.028[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.505.029[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.538.314[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   748.12 MiB
[34m0.00.538.326[0m [32mI [0mllama_memory_recurrent: size =  748.12 MiB (     1 cells,  65 layers,  1 seqs  4 rs_seq), R (f32):   28.12 MiB, S (f32):  720.00 MiB
[34m0.00.538.328[0m [33mD llama_context: enumerating backends
[0m[34m0.00.538.335[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.538.337[0m [32mI [0msched_reserve: reserving ...
[34m0.00.538.341[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.547.642[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.547.650[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.547.651[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.548.502[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.548.503[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.548.503[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.549.236[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.549.237[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.549.924[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.549.925[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.551.094[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.551.781[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.552.454[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   824.02 MiB
[34m0.00.552.456[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.00.552.456[0m [32mI [0msched_reserve: graph nodes  = 4904
[34m0.00.552.456[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.552.457[0m [32mI [0msched_reserve: reserve took 14.12 ms, sched copies = 1
[34m0.00.552.666[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.552.666[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 31759 + (34343 = 16386 +   17132 +     824) +      -33447 |
[34m0.00.552.666[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                   1214 =   682 +       0 +     532                |
[34m0.00.580.974[0m [32mI [0mcommon_params_fit_impl: projected to use 34343 MiB of device memory vs. 31759 MiB of free device memory
[34m0.00.580.977[0m [32mI [0mcommon_params_fit_impl: cannot meet free memory target of 1024 MiB, need to reduce device memory by 3607 MiB
[34m0.00.611.827[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.611.847[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.611.850[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.611.850[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.611.851[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.611.854[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.611.854[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.611.855[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.611.855[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.611.855[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.611.855[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.611.855[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.611.857[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.611.857[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.611.857[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.611.857[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.611.858[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.611.859[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.611.864[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.611.865[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.611.865[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.611.865[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.611.865[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.611.865[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.611.866[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.611.867[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.611.868[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.611.868[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.611.869[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.611.869[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.611.869[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.611.869[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.611.870[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.611.870[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.611.870[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.611.870[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.611.871[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.611.871[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.611.871[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.611.871[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.628.787[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.633.299[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.650.032[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.650.033[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.650.034[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.650.034[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.650.034[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.650.036[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.650.036[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.650.037[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.650.037[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.650.038[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.650.038[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.650.038[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.650.039[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.650.040[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.650.040[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.650.040[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.650.040[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.650.041[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.650.042[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.650.044[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.650.127[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32508 MiB free
[34m0.00.719.848[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.00.734.939[0m [32mI [0mload: 0 unused tokens
[34m0.00.734.947[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.00.734.948[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.00.734.948[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.00.734.948[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.00.734.949[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.00.734.949[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.00.734.949[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.00.734.949[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.00.734.949[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.00.734.950[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.00.735.169[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.00.736.392[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.00.736.462[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.00.736.646[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.00.738.905[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.00.739.268[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.00.742.756[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.00.747.482[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.00.748.770[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.00.749.762[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.00.750.513[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.00.751.475[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.00.760.958[0m [32mI [0mload: printing all EOG tokens:
[34m0.00.760.961[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.00.760.961[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.00.760.962[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.00.760.962[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.00.760.962[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.00.761.405[0m [32mI [0mload: special tokens cache size = 33
[34m0.00.808.952[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.00.808.960[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.00.808.960[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.00.808.960[0m [32mI [0mprint_info: no_alloc              = 1
[34m0.00.808.960[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.00.808.961[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.00.808.961[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.00.808.961[0m [32mI [0mprint_info: n_layer               = 65
[34m0.00.808.964[0m [32mI [0mprint_info: n_head                = 24
[34m0.00.808.965[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.00.808.965[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.00.808.965[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.00.808.966[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.00.808.966[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.00.808.966[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.00.808.967[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.00.808.968[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.00.808.968[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.00.808.969[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.00.808.970[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.00.808.970[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.00.808.970[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.00.808.971[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.00.808.971[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.00.808.971[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.00.808.972[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.00.808.972[0m [32mI [0mprint_info: n_expert              = 0
[34m0.00.808.972[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.00.808.972[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.00.808.972[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.00.808.972[0m [32mI [0mprint_info: causal attn           = 1
[34m0.00.808.972[0m [32mI [0mprint_info: pooling type          = -1
[34m0.00.808.972[0m [32mI [0mprint_info: rope type             = 40
[34m0.00.808.972[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.00.808.973[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.00.808.974[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.00.808.974[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.00.808.974[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.00.808.974[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.00.808.975[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.00.808.975[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.00.808.975[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.00.808.975[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.00.808.975[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.00.808.975[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.00.808.975[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.00.808.976[0m [32mI [0mprint_info: model type            = 27B
[34m0.00.808.976[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.00.808.976[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.00.808.977[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.00.808.977[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.00.808.978[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.00.808.978[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.00.808.978[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.00.808.978[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.00.808.978[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.00.808.978[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.00.808.978[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.00.808.978[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.00.808.979[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.00.808.979[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.00.808.979[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.00.808.979[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.00.808.979[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.00.808.979[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.00.808.979[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.00.808.979[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.00.808.979[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.00.808.979[0m [32mI [0mprint_info: max token length      = 256
[34m0.00.808.980[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = false, direct_io = false)
[34m0.00.809.037[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.037[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.037[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.037[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.037[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.038[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.038[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.038[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.038[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.038[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.038[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.038[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.038[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.039[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.040[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.040[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.040[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.040[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.040[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.040[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.040[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.040[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.040[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.041[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.042[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.042[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.042[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.042[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.042[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.042[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.042[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.042[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.043[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.043[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.043[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.043[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.043[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.043[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.043[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.043[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.043[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.044[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.044[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.044[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.044[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.044[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.044[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.044[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.00.809.112[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.00.809.118[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.00.809.121[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.00.809.125[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.00.809.129[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.00.809.132[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.00.809.134[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.00.809.139[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.00.809.142[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.00.809.145[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.00.809.160[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.00.809.163[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.00.809.166[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.00.809.170[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.00.809.173[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.00.809.175[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.00.809.178[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.00.809.181[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.00.809.184[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.00.809.187[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.00.809.190[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.00.809.193[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.00.809.195[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.00.809.198[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.00.809.201[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.00.809.204[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.00.809.207[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.00.809.209[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.00.809.212[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.00.809.214[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.00.809.217[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.00.809.220[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.00.809.223[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.00.809.226[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.00.809.228[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.00.809.232[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.00.809.235[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.00.809.238[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.00.809.241[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.00.809.243[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.00.809.246[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.00.809.248[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.00.809.251[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.00.809.254[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.00.809.256[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.00.809.259[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.00.809.263[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.00.809.271[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.00.809.274[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.00.809.276[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.00.809.281[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.00.809.297[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.00.809.300[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.00.809.303[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.00.809.305[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.00.809.308[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.00.809.311[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.00.809.314[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.00.809.318[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.00.809.320[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.00.809.323[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.00.809.326[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.00.809.329[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.00.809.331[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.00.809.334[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.00.809.337[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.00.809.339[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.00.809.342[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.00.809.344[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.00.809.348[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.00.809.350[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.00.809.353[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.00.809.356[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.00.809.359[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.00.809.362[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.00.809.364[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.00.809.367[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.00.809.369[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.00.809.372[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.00.809.375[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.00.809.378[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.00.809.381[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.00.809.383[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.00.809.386[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.00.809.389[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.00.809.391[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.00.809.394[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.00.809.396[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.00.809.399[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.00.809.402[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.00.809.405[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.00.809.409[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.00.809.411[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.00.809.414[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.00.809.417[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.00.809.419[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.00.809.422[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.00.809.424[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.00.809.427[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.00.809.429[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.00.809.433[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.00.809.436[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.00.809.439[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.00.809.445[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.00.809.447[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.00.809.450[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.00.809.453[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.00.809.455[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.00.809.457[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.00.809.460[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.00.809.463[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.00.809.466[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.00.809.468[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.00.809.472[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.00.809.475[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.00.809.477[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.00.809.480[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.00.809.482[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.00.809.485[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.00.809.487[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.00.809.490[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.00.809.492[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.00.809.495[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.00.809.497[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.00.809.501[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.00.809.504[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.00.809.506[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.00.809.509[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.00.809.511[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.00.809.514[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.00.809.516[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.00.809.519[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.00.809.521[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.00.809.524[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.00.809.526[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.00.809.530[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.00.809.532[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.00.809.535[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.00.809.539[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.00.809.541[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.00.809.551[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.00.809.556[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.00.809.561[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.00.809.565[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.00.809.568[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.00.809.571[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.00.809.574[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.00.809.578[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.00.809.581[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.00.809.583[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.00.809.586[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.00.809.589[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.00.809.592[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.00.809.595[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.00.809.598[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.00.809.601[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.00.809.606[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.00.809.609[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.00.809.613[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.00.809.616[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.00.809.618[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.00.809.621[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.00.809.624[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.00.809.627[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.00.809.630[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.00.809.632[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.00.809.635[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.00.809.638[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.00.809.641[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.00.809.644[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.00.809.647[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.00.809.650[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.00.809.652[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.00.809.655[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.00.809.657[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.00.809.660[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.00.809.663[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.00.809.666[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.00.809.668[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.00.809.671[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.00.809.675[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.00.809.677[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.00.809.680[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.00.809.683[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.00.809.685[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.00.809.688[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.00.809.690[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.00.809.693[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.00.809.696[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.00.809.698[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.00.809.701[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.00.809.705[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.00.809.708[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.00.809.711[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.00.809.713[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.00.809.716[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.00.809.719[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.00.809.721[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.00.809.724[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.00.809.727[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.00.809.729[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.00.809.732[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.00.809.736[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.00.809.738[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.00.809.741[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.00.809.744[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.00.809.748[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.00.809.750[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.00.809.753[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.00.809.759[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.00.809.761[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.00.809.764[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.00.809.767[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.00.809.770[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.00.809.773[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.00.809.776[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.00.809.778[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.00.809.781[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.00.809.784[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.00.809.786[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.00.809.789[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.00.809.792[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.00.809.795[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.00.809.797[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.00.809.801[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.00.809.804[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.00.809.806[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.00.809.809[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.00.809.811[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.00.809.814[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.00.809.817[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.00.809.820[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.00.809.822[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.00.809.825[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.00.809.828[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.00.809.830[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.00.809.834[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.00.809.836[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.00.809.839[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.00.809.842[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.00.809.844[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.00.809.847[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.00.809.849[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.00.809.852[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.00.809.855[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.00.809.857[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.00.809.860[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.00.809.864[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.00.809.866[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.00.809.869[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.00.809.871[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.00.809.874[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.00.809.876[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.00.809.880[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.00.809.882[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.00.809.885[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.00.809.887[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.00.809.890[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.00.809.894[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.00.809.897[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.00.809.900[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.00.809.903[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.00.809.908[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.00.809.911[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.00.809.913[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.00.809.916[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.00.809.918[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.00.809.921[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.00.809.924[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.00.809.928[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.00.809.930[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.00.809.933[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.00.809.935[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.00.809.938[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.00.809.941[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.00.809.943[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.00.809.946[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.00.809.949[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.00.809.951[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.00.809.954[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.00.809.957[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.00.809.960[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.00.809.962[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.00.809.965[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.00.809.968[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.00.809.970[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.00.809.973[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.00.809.976[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.00.809.979[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.00.809.981[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.00.809.984[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.00.809.988[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.00.809.991[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.00.809.993[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.00.809.996[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.00.809.998[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.00.810.001[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.00.810.004[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.00.810.007[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.00.810.009[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.00.810.012[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.00.810.015[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.00.810.018[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.00.810.021[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.00.810.024[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.00.810.026[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.00.810.029[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.00.810.032[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.00.810.034[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.00.810.037[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.00.810.040[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.00.810.042[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.00.810.046[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.00.810.049[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.00.810.054[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.00.810.060[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.00.810.063[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.00.810.065[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.00.810.068[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.00.810.071[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.00.810.073[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.00.810.076[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.00.810.078[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.00.810.081[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.00.810.084[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.00.810.088[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.00.810.090[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.00.810.093[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.00.810.096[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.00.810.098[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.00.810.101[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.00.810.103[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.00.810.106[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.00.810.108[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.00.810.111[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.00.810.113[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.00.810.117[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.00.810.120[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.00.810.122[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.00.810.125[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.00.810.128[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.00.810.130[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.00.810.133[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.00.810.135[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.00.810.138[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.00.810.141[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.00.810.143[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.00.810.147[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.00.810.149[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.00.810.152[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.00.810.155[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.00.810.157[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.00.810.160[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.00.810.163[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.00.810.165[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.00.810.168[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.00.810.170[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.00.810.173[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.00.810.176[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.00.810.179[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.00.810.181[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.00.810.184[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.00.810.186[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.00.810.189[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.00.810.192[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.00.810.196[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.00.810.198[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.00.810.201[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.00.810.207[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.00.810.210[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.00.810.213[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.00.810.216[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.00.810.218[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.00.810.221[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.00.810.223[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.00.810.226[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.00.810.229[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.00.810.231[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.00.810.235[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.00.810.237[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.00.810.241[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.00.810.244[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.00.810.246[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.00.810.249[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.00.810.252[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.00.810.254[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.00.810.257[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.00.810.259[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.00.810.262[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.00.810.265[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.00.810.268[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.00.810.272[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.00.810.274[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.00.810.277[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.00.810.280[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.00.810.283[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.00.810.285[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.00.810.288[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.00.810.291[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.00.810.294[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.00.810.296[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.00.810.299[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.00.810.302[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.00.810.305[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.00.810.308[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.00.810.311[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.00.810.314[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.00.810.317[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.00.810.319[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.00.810.322[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.00.810.325[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.00.810.327[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.00.810.330[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.00.810.333[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.00.810.336[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.00.810.339[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.00.810.342[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.00.810.345[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.00.810.349[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.00.810.351[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.00.810.354[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.00.810.360[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.00.810.363[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.00.810.366[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.00.810.369[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.00.810.372[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.00.810.375[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.00.810.378[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.00.810.381[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.00.810.384[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.00.810.386[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.00.810.389[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.00.810.392[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.00.810.395[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.00.810.397[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.00.810.400[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.00.810.404[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.00.810.407[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.00.810.409[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.00.810.412[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.00.810.415[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.00.810.417[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.00.810.420[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.00.810.423[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.00.810.426[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.00.810.429[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.00.810.431[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.00.810.435[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.00.810.438[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.00.810.440[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.00.810.443[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.00.810.446[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.00.810.448[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.00.810.451[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.00.810.454[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.00.810.457[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.00.810.460[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.00.810.462[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.00.810.466[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.00.810.469[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.00.810.471[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.00.810.474[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.00.810.477[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.00.810.480[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.00.810.482[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.00.810.485[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.00.810.488[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.00.810.491[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.00.810.493[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.00.810.497[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.00.810.500[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.00.810.505[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.00.810.508[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.00.810.511[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.00.810.517[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.00.810.519[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.00.810.522[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.00.810.525[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.00.810.528[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.00.810.530[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.00.810.534[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.00.810.537[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.00.810.540[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.00.810.545[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.00.810.549[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.00.810.552[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.00.810.555[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.00.810.558[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.00.810.560[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.00.810.563[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.00.810.566[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.00.810.569[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.00.810.573[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.00.810.575[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.00.810.578[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.00.810.581[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.00.810.584[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.00.810.587[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.00.810.590[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.00.810.593[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.00.810.595[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.00.810.598[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.00.810.601[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.00.810.604[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.00.810.607[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.00.810.610[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.00.810.612[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.00.810.615[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.00.810.618[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.00.810.621[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.00.810.624[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.00.810.627[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.00.810.630[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.00.810.633[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.00.810.637[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.00.810.640[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.00.810.643[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.00.810.646[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.00.810.648[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.00.810.651[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.00.810.654[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.00.810.657[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.00.810.660[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.00.810.663[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.00.810.667[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.00.810.671[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.00.810.674[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.00.810.680[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.00.810.683[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.00.810.686[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.00.810.689[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.00.810.692[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.00.810.694[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.00.810.697[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.00.810.700[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.00.810.703[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.00.810.707[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.00.810.710[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.00.810.713[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.00.810.716[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.00.810.718[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.00.810.721[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.00.810.724[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.00.810.727[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.00.810.730[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.00.810.733[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.00.810.736[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.00.810.740[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.00.810.743[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.00.810.746[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.00.810.749[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.00.810.752[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.00.810.755[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.00.810.758[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.00.810.760[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.00.810.763[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.00.810.766[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.00.810.769[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.00.810.773[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.00.810.776[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.00.810.779[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.00.810.782[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.00.810.785[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.00.810.788[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.00.810.790[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.00.810.794[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.00.810.796[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.00.810.799[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.00.810.802[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.00.810.805[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.00.810.809[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.00.810.812[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.00.810.815[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.00.810.818[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.00.810.821[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.00.810.824[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.00.810.827[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.00.810.832[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.00.810.835[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.00.810.837[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.00.810.844[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.00.810.848[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.00.810.851[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.00.810.854[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.00.810.857[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.00.810.860[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.00.810.862[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.00.810.866[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.00.810.868[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.00.810.871[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.00.810.874[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.00.810.877[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.00.810.881[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.00.810.884[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.00.810.887[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.00.810.890[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.00.810.893[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.00.810.896[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.00.810.899[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.00.810.902[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.00.810.904[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.00.810.907[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.00.810.910[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.00.810.914[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.00.810.917[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.00.810.920[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.00.810.923[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.00.810.926[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.00.810.929[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.00.810.932[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.00.810.935[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.00.810.938[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.00.810.941[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.00.810.943[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.00.810.947[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.00.810.950[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.00.810.953[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.00.810.956[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.00.810.959[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.00.810.962[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.00.810.965[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.00.810.968[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.00.810.971[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.00.810.974[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.00.810.976[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.00.810.980[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.00.810.983[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.00.810.986[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.00.810.988[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.00.810.992[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.00.810.996[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.00.810.999[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.00.811.002[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.00.811.008[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.00.811.011[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.00.811.014[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.00.811.018[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.00.811.021[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.00.811.024[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.00.811.027[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.00.811.030[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.00.811.033[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.00.811.036[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.00.811.039[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.00.811.042[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.00.811.044[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.00.811.047[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.00.811.051[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.00.811.054[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.00.811.057[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.00.811.060[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.00.811.062[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.00.811.065[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.00.811.068[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.00.811.071[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.00.811.074[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.00.811.077[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.00.811.080[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.00.811.083[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.00.811.088[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.00.811.091[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.00.811.094[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.00.811.097[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.00.811.100[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.00.811.103[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.00.811.106[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.00.811.109[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.00.811.112[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.00.811.115[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.00.811.117[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.00.811.122[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.00.811.124[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.00.811.127[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.00.811.130[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.00.811.133[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.00.811.136[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.00.811.139[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.00.811.142[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.00.811.145[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.00.811.148[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.00.811.150[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.00.811.154[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.00.811.157[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.00.811.161[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.00.811.164[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.00.811.167[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.00.811.174[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.00.811.177[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.00.811.180[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.00.811.183[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.00.811.185[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.00.811.188[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.00.811.192[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.00.811.196[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.00.811.198[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.00.811.201[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.00.811.204[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.00.811.207[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.00.811.210[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.00.811.213[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.00.811.216[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.00.811.219[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.00.811.222[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.00.811.226[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.00.811.229[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.00.811.232[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.00.811.235[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.00.811.238[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.00.811.241[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.00.811.244[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.00.811.247[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.00.811.250[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.00.811.253[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.00.811.256[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.00.811.261[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.00.811.264[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.00.811.267[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.00.811.270[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.00.811.273[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.00.811.276[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.00.811.279[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.00.811.282[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.00.811.285[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.00.811.289[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.00.811.292[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.00.811.296[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.00.811.299[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.00.811.302[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.00.811.305[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.00.811.308[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.00.811.311[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.00.811.314[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.00.811.317[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.00.811.320[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.00.811.323[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.00.811.327[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.00.811.332[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.00.811.335[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.00.811.338[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.00.811.345[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.00.811.348[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.00.811.351[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.00.811.354[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.00.811.357[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.00.811.360[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.00.811.363[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.00.811.366[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.00.811.369[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.00.811.373[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.00.811.377[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.00.811.380[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.00.811.383[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.00.811.386[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.00.811.389[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.00.811.392[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.00.811.395[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.00.811.398[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.00.811.401[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.00.811.404[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.00.811.408[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.00.811.411[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.00.811.414[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.00.811.417[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.00.811.421[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.00.811.424[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.00.811.427[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.00.811.429[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.00.811.432[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.00.811.436[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.00.811.439[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.00.811.443[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.00.811.446[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.00.811.449[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.00.811.452[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.00.811.455[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.00.811.458[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.00.811.461[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.00.811.464[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.00.811.468[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.00.811.471[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.00.811.473[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.00.811.478[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.00.811.481[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.00.811.484[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.00.811.487[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.00.811.490[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.00.811.493[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.00.811.497[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.00.811.500[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.00.811.504[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.00.811.507[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.00.811.511[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.00.811.518[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.00.811.522[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.00.811.525[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.00.811.528[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.00.811.531[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.00.811.534[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.00.811.537[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.00.811.540[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.00.811.547[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.00.811.552[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.00.811.555[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.00.811.559[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.00.811.562[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.00.811.565[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.00.811.568[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.00.811.571[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.00.811.574[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.00.811.577[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.00.811.580[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.00.811.583[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.00.811.586[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.00.811.590[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.00.811.594[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.00.811.597[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.00.811.600[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.00.811.603[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.00.811.606[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.00.811.609[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.00.811.613[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.00.811.616[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.00.811.619[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.00.811.622[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.00.811.625[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.00.811.628[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.00.811.632[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.00.811.636[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.00.811.639[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.00.811.642[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.00.811.645[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.00.811.649[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.00.811.652[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.00.811.655[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.00.811.658[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.00.811.661[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.00.811.664[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.00.811.668[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.00.811.671[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.00.811.675[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.00.811.678[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.00.811.681[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.00.811.686[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.00.811.690[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.00.811.693[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.00.811.700[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.00.811.704[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.00.811.708[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.00.811.712[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.00.811.716[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.00.811.719[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.00.811.723[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.00.811.726[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.00.811.731[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.00.811.735[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.00.811.738[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.00.811.746[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.00.811.749[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.00.811.753[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.00.811.758[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.00.811.761[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.00.811.765[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.00.811.769[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.00.811.773[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.00.811.777[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.00.811.784[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.00.812.867[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.00.812.953[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.00.812.954[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.00.812.954[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.00.812.955[0m [32mI [0mload_tensors:          CPU model buffer size =     0.00 MiB
[34m0.00.812.955[0m [32mI [0mload_tensors:        SYCL0 model buffer size =     0.00 MiB
[34m0.00.815.671[0m [32mI [0mllama_context: constructing llama_context
[34m0.00.815.673[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.00.815.673[0m [32mI [0mllama_context: n_ctx         = 4096
[34m0.00.815.673[0m [32mI [0mllama_context: n_ctx_seq     = 4096
[34m0.00.815.673[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.00.815.673[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.00.815.673[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.00.815.674[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.00.815.674[0m [32mI [0mllama_context: kv_unified    = false
[34m0.00.815.675[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.00.815.675[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.00.815.675[0m [32mI [0mllama_context: n_rs_seq      = 4
[34m0.00.815.676[0m [35mW llama_context: n_ctx_seq (4096) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.00.815.681[0m [33mD set_abort_callback: call
[0m[34m0.00.815.720[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.00.815.743[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.00.815.743[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.00.815.743[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.00.815.744[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.00.815.747[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.00.815.747[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.00.815.747[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.00.815.747[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.00.815.748[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.00.815.749[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.00.815.749[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.00.815.749[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.00.815.749[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.00.815.759[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.00.815.760[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.00.815.760[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.00.815.761[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.00.815.761[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.00.815.761[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.00.815.761[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.00.815.762[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.00.815.762[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.00.815.763[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.00.815.763[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.00.815.763[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.00.815.763[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.00.815.763[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.00.815.763[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.00.815.764[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.00.815.764[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.00.815.764[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.00.815.764[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.00.815.765[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.00.815.765[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.00.815.765[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.00.815.765[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.00.815.766[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.00.815.766[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.00.815.766[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.00.815.766[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.00.815.766[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.00.815.767[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.00.815.767[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.00.815.767[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.00.815.767[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.00.815.767[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.00.815.767[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.00.815.767[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.00.815.768[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.00.815.768[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.00.815.768[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.00.815.768[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.00.815.768[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.00.815.769[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.00.815.769[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.00.815.769[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.00.815.770[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.00.815.770[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.00.815.770[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.00.815.770[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.00.815.770[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.00.815.771[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.00.815.771[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.00.815.771[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.00.815.772[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.00.815.772[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =     0.00 MiB
[34m0.00.815.774[0m [32mI [0mllama_kv_cache: size =  256.00 MiB (  4096 cells,  16 layers,  1/1 seqs), K (f16):  128.00 MiB, V (f16):  128.00 MiB
[34m0.00.815.775[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.00.815.775[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.00.815.776[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.00.815.777[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.00.815.778[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.00.815.778[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.00.815.778[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.00.815.778[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.00.815.779[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.00.815.779[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.00.815.779[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.00.815.779[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.00.815.779[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.00.815.780[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.00.815.780[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.00.815.780[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.00.815.780[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.00.815.780[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.00.815.780[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.00.815.781[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.00.815.781[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.00.815.781[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.00.815.781[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.00.815.782[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.00.815.782[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.00.815.783[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.00.815.783[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.00.815.783[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.00.815.783[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.00.815.783[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.00.815.783[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.00.815.784[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.00.815.784[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.00.815.784[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.00.815.784[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.00.815.784[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.00.815.785[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.00.815.785[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.00.815.785[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.00.815.785[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.00.815.785[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.00.815.786[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.00.815.786[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.00.815.786[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.00.815.786[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.00.815.786[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.00.815.786[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.00.815.787[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.00.815.787[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.00.815.788[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.00.815.788[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.00.815.788[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.00.815.788[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.00.815.788[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.00.815.789[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.00.815.789[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.00.815.789[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.00.815.789[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.00.815.789[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.00.815.790[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.00.815.790[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.00.815.790[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.00.815.790[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.00.815.790[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.00.815.790[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.00.815.791[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.00.815.791[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.00.823.984[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   748.12 MiB
[34m0.00.823.988[0m [32mI [0mllama_memory_recurrent: size =  748.12 MiB (     1 cells,  65 layers,  1 seqs  4 rs_seq), R (f32):   28.12 MiB, S (f32):  720.00 MiB
[34m0.00.823.989[0m [33mD llama_context: enumerating backends
[0m[34m0.00.823.990[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.00.823.990[0m [32mI [0msched_reserve: reserving ...
[34m0.00.823.991[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.00.830.674[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.00.830.677[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.00.830.678[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.831.478[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.00.831.479[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.00.831.480[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.832.189[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.00.832.190[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.00.832.881[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.00.832.882[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.834.361[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.00.835.050[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.00.835.729[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   513.02 MiB
[34m0.00.835.731[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =    28.02 MiB
[34m0.00.835.731[0m [32mI [0msched_reserve: graph nodes  = 4904
[34m0.00.835.731[0m [32mI [0msched_reserve: graph splits = 2
[34m0.00.835.732[0m [32mI [0msched_reserve: reserve took 11.74 ms, sched copies = 1
[34m0.00.835.902[0m [32mI [0mcommon_memory_breakdown_print: | memory breakdown [MiB]                 | total    free     self   model   context   compute    unaccounted |
[34m0.00.835.903[0m [32mI [0mcommon_memory_breakdown_print: |   - SYCL0 (Intel(R) Graphics [0xe223]) | 32656 = 31759 + (17904 = 16386 +    1004 +     513) +      -17008 |
[34m0.00.835.903[0m [32mI [0mcommon_memory_breakdown_print: |   - Host                               |                    710 =   682 +       0 +      28                |
[34m0.00.863.577[0m [32mI [0mcommon_params_fit_impl: context size reduced from 262144 to 205312 -> need 3620 MiB less memory in total
[34m0.00.863.579[0m [32mI [0mcommon_params_fit_impl: entire model can be fit by reducing context
[34m0.00.863.580[0m [32mI [0mcommon_fit_params: successfully fit params to free device memory
[34m0.00.863.583[0m [32mI [0mcommon_fit_params: fitting params to free memory took 0.64 seconds
[34m0.00.894.655[0m [32mI [0mllama_model_loader: loaded meta data with 52 key-value pairs and 866 tensors from /home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf (version GGUF V3 (latest))
[34m0.00.894.675[0m [32mI [0mllama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
[34m0.00.894.678[0m [32mI [0mllama_model_loader: - kv   0:                       general.architecture str              = qwen35
[34m0.00.894.678[0m [32mI [0mllama_model_loader: - kv   1:                               general.type str              = model
[34m0.00.894.679[0m [32mI [0mllama_model_loader: - kv   2:                     general.sampling.top_k i32              = 20
[34m0.00.894.681[0m [32mI [0mllama_model_loader: - kv   3:                     general.sampling.top_p f32              = 0.950000
[34m0.00.894.682[0m [32mI [0mllama_model_loader: - kv   4:                      general.sampling.temp f32              = 1.000000
[34m0.00.894.682[0m [32mI [0mllama_model_loader: - kv   5:                               general.name str              = Qwen3.6-27B
[34m0.00.894.682[0m [32mI [0mllama_model_loader: - kv   6:                           general.basename str              = Qwen3.6-27B
[34m0.00.894.682[0m [32mI [0mllama_model_loader: - kv   7:                       general.quantized_by str              = Unsloth
[34m0.00.894.683[0m [32mI [0mllama_model_loader: - kv   8:                         general.size_label str              = 27B
[34m0.00.894.683[0m [32mI [0mllama_model_loader: - kv   9:                            general.license str              = apache-2.0
[34m0.00.894.684[0m [32mI [0mllama_model_loader: - kv  10:                       general.license.link str              = https://huggingface.co/Qwen/Qwen3.6-2...
[34m0.00.894.684[0m [32mI [0mllama_model_loader: - kv  11:                           general.repo_url str              = https://huggingface.co/unsloth
[34m0.00.894.685[0m [32mI [0mllama_model_loader: - kv  12:                   general.base_model.count u32              = 1
[34m0.00.894.685[0m [32mI [0mllama_model_loader: - kv  13:                  general.base_model.0.name str              = Qwen3.6 27B
[34m0.00.894.685[0m [32mI [0mllama_model_loader: - kv  14:          general.base_model.0.organization str              = Qwen
[34m0.00.894.685[0m [32mI [0mllama_model_loader: - kv  15:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen3.6-27B
[34m0.00.894.691[0m [32mI [0mllama_model_loader: - kv  16:                               general.tags arr[str,2]       = ["unsloth", "image-text-to-text"]
[34m0.00.894.691[0m [32mI [0mllama_model_loader: - kv  17:                         qwen35.block_count u32              = 65
[34m0.00.894.691[0m [32mI [0mllama_model_loader: - kv  18:                      qwen35.context_length u32              = 262144
[34m0.00.894.692[0m [32mI [0mllama_model_loader: - kv  19:                    qwen35.embedding_length u32              = 5120
[34m0.00.894.692[0m [32mI [0mllama_model_loader: - kv  20:                 qwen35.feed_forward_length u32              = 17408
[34m0.00.894.692[0m [32mI [0mllama_model_loader: - kv  21:                qwen35.attention.head_count u32              = 24
[34m0.00.894.692[0m [32mI [0mllama_model_loader: - kv  22:             qwen35.attention.head_count_kv u32              = 4
[34m0.00.894.693[0m [32mI [0mllama_model_loader: - kv  23:             qwen35.rope.dimension_sections arr[i32,4]       = [11, 11, 10, 0]
[34m0.00.894.694[0m [32mI [0mllama_model_loader: - kv  24:                      qwen35.rope.freq_base f32              = 10000000.000000
[34m0.00.894.695[0m [32mI [0mllama_model_loader: - kv  25:    qwen35.attention.layer_norm_rms_epsilon f32              = 0.000001
[34m0.00.894.696[0m [32mI [0mllama_model_loader: - kv  26:                qwen35.attention.key_length u32              = 256
[34m0.00.894.696[0m [32mI [0mllama_model_loader: - kv  27:              qwen35.attention.value_length u32              = 256
[34m0.00.894.696[0m [32mI [0mllama_model_loader: - kv  28:                     qwen35.ssm.conv_kernel u32              = 4
[34m0.00.894.696[0m [32mI [0mllama_model_loader: - kv  29:                      qwen35.ssm.state_size u32              = 128
[34m0.00.894.697[0m [32mI [0mllama_model_loader: - kv  30:                     qwen35.ssm.group_count u32              = 16
[34m0.00.894.697[0m [32mI [0mllama_model_loader: - kv  31:                  qwen35.ssm.time_step_rank u32              = 48
[34m0.00.894.697[0m [32mI [0mllama_model_loader: - kv  32:                      qwen35.ssm.inner_size u32              = 6144
[34m0.00.894.697[0m [32mI [0mllama_model_loader: - kv  33:             qwen35.full_attention_interval u32              = 4
[34m0.00.894.698[0m [32mI [0mllama_model_loader: - kv  34:                qwen35.rope.dimension_count u32              = 64
[34m0.00.894.698[0m [32mI [0mllama_model_loader: - kv  35:                qwen35.nextn_predict_layers u32              = 1
[34m0.00.894.698[0m [32mI [0mllama_model_loader: - kv  36:                       tokenizer.ggml.model str              = gpt2
[34m0.00.894.698[0m [32mI [0mllama_model_loader: - kv  37:                         tokenizer.ggml.pre str              = qwen35
[34m0.00.911.457[0m [32mI [0mllama_model_loader: - kv  38:                      tokenizer.ggml.tokens arr[str,248320]  = ["!", "\"", "#", "$", "%", "&", "'", ...
[34m0.00.915.957[0m [32mI [0mllama_model_loader: - kv  39:                  tokenizer.ggml.token_type arr[i32,248320]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
[34m0.00.932.362[0m [32mI [0mllama_model_loader: - kv  40:                      tokenizer.ggml.merges arr[str,247587]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
[34m0.00.932.364[0m [32mI [0mllama_model_loader: - kv  41:                tokenizer.ggml.eos_token_id u32              = 248046
[34m0.00.932.364[0m [32mI [0mllama_model_loader: - kv  42:            tokenizer.ggml.padding_token_id u32              = 248055
[34m0.00.932.364[0m [32mI [0mllama_model_loader: - kv  43:                tokenizer.ggml.bos_token_id u32              = 248044
[34m0.00.932.365[0m [32mI [0mllama_model_loader: - kv  44:               tokenizer.ggml.add_bos_token bool             = false
[34m0.00.932.367[0m [32mI [0mllama_model_loader: - kv  45:                    tokenizer.chat_template str              = {%- set image_count = namespace(value...
[34m0.00.932.367[0m [32mI [0mllama_model_loader: - kv  46:               general.quantization_version u32              = 2
[34m0.00.932.367[0m [32mI [0mllama_model_loader: - kv  47:                          general.file_type u32              = 15
[34m0.00.932.368[0m [32mI [0mllama_model_loader: - kv  48:                      quantize.imatrix.file str              = Qwen3.6-27B-GGUF/imatrix_unsloth.gguf
[34m0.00.932.368[0m [32mI [0mllama_model_loader: - kv  49:                   quantize.imatrix.dataset str              = unsloth_calibration_Qwen3.6-27B.txt
[34m0.00.932.368[0m [32mI [0mllama_model_loader: - kv  50:             quantize.imatrix.entries_count u32              = 496
[34m0.00.932.369[0m [32mI [0mllama_model_loader: - kv  51:              quantize.imatrix.chunks_count u32              = 76
[34m0.00.932.369[0m [32mI [0mllama_model_loader: - type  f32:  456 tensors
[34m0.00.932.370[0m [32mI [0mllama_model_loader: - type q8_0:   49 tensors
[34m0.00.932.370[0m [32mI [0mllama_model_loader: - type q4_K:  225 tensors
[34m0.00.932.370[0m [32mI [0mllama_model_loader: - type q5_K:   70 tensors
[34m0.00.932.370[0m [32mI [0mllama_model_loader: - type q6_K:   66 tensors
[34m0.00.932.371[0m [32mI [0mprint_info: file format = GGUF V3 (latest)
[34m0.00.932.372[0m [32mI [0mprint_info: file type   = Q4_K - Medium
[34m0.00.932.375[0m [32mI [0mprint_info: file size   = 16.67 GiB (5.24 BPW) 
[34m0.00.932.442[0m [32mI [0mllama_prepare_model_devices: using device SYCL0 (Intel(R) Graphics [0xe223]) (unknown id) - 32508 MiB free
[34m0.00.999.869[0m [33mD init_tokenizer: initializing tokenizer for type 2
[0m[34m0.01.014.651[0m [32mI [0mload: 0 unused tokens
[34m0.01.014.659[0m [33mD load: control token: 248075 '<tts_text_bos_single>' is not marked as EOG
[0m[34m0.01.014.659[0m [33mD load: control token: 248073 '<tts_text_bos>' is not marked as EOG
[0m[34m0.01.014.660[0m [33mD load: control token: 248072 '<tts_pad>' is not marked as EOG
[0m[34m0.01.014.660[0m [33mD load: control token: 248071 '<|audio_end|>' is not marked as EOG
[0m[34m0.01.014.661[0m [33mD load: control token: 248061 '<|fim_middle|>' is not marked as EOG
[0m[34m0.01.014.661[0m [33mD load: control token: 248055 '<|vision_pad|>' is not marked as EOG
[0m[34m0.01.014.661[0m [33mD load: control token: 248052 '<|quad_end|>' is not marked as EOG
[0m[34m0.01.014.661[0m [33mD load: control token: 248049 '<|box_start|>' is not marked as EOG
[0m[34m0.01.014.661[0m [33mD load: control token: 248048 '<|object_ref_end|>' is not marked as EOG
[0m[34m0.01.014.662[0m [33mD load: control token: 248045 '<|im_start|>' is not marked as EOG
[0m[34m0.01.014.901[0m [33mD load: control token: 248057 '<|video_pad|>' is not marked as EOG
[0m[34m0.01.016.106[0m [33mD load: control token: 248070 '<|audio_start|>' is not marked as EOG
[0m[34m0.01.016.174[0m [33mD load: control token: 248056 '<|image_pad|>' is not marked as EOG
[0m[34m0.01.016.346[0m [33mD load: control token: 248054 '<|vision_end|>' is not marked as EOG
[0m[34m0.01.018.608[0m [33mD load: control token: 248060 '<|fim_prefix|>' is not marked as EOG
[0m[34m0.01.018.966[0m [33mD load: control token: 248050 '<|box_end|>' is not marked as EOG
[0m[34m0.01.022.376[0m [33mD load: control token: 248074 '<tts_text_eod>' is not marked as EOG
[0m[34m0.01.027.138[0m [33mD load: control token: 248053 '<|vision_start|>' is not marked as EOG
[0m[34m0.01.028.456[0m [33mD load: control token: 248062 '<|fim_suffix|>' is not marked as EOG
[0m[34m0.01.029.431[0m [33mD load: control token: 248047 '<|object_ref_start|>' is not marked as EOG
[0m[34m0.01.030.168[0m [33mD load: control token: 248051 '<|quad_start|>' is not marked as EOG
[0m[34m0.01.031.127[0m [33mD load: control token: 248076 '<|audio_pad|>' is not marked as EOG
[0m[34m0.01.040.691[0m [32mI [0mload: printing all EOG tokens:
[34m0.01.040.693[0m [32mI [0mload:   - 248044 ('<|endoftext|>')
[34m0.01.040.694[0m [32mI [0mload:   - 248046 ('<|im_end|>')
[34m0.01.040.694[0m [32mI [0mload:   - 248063 ('<|fim_pad|>')
[34m0.01.040.695[0m [32mI [0mload:   - 248064 ('<|repo_name|>')
[34m0.01.040.695[0m [32mI [0mload:   - 248065 ('<|file_sep|>')
[34m0.01.041.144[0m [32mI [0mload: special tokens cache size = 33
[34m0.01.086.497[0m [32mI [0mload: token to piece cache size = 1.7581 MB
[34m0.01.086.505[0m [32mI [0mprint_info: arch                  = qwen35
[34m0.01.086.506[0m [32mI [0mprint_info: vocab_only            = 0
[34m0.01.086.506[0m [32mI [0mprint_info: no_alloc              = 0
[34m0.01.086.506[0m [32mI [0mprint_info: n_ctx_train           = 262144
[34m0.01.086.506[0m [32mI [0mprint_info: n_embd                = 5120
[34m0.01.086.507[0m [32mI [0mprint_info: n_embd_inp            = 5120
[34m0.01.086.507[0m [32mI [0mprint_info: n_layer               = 65
[34m0.01.086.509[0m [32mI [0mprint_info: n_head                = 24
[34m0.01.086.510[0m [32mI [0mprint_info: n_head_kv             = 4
[34m0.01.086.510[0m [32mI [0mprint_info: n_rot                 = 64
[34m0.01.086.510[0m [32mI [0mprint_info: n_swa                 = 0
[34m0.01.086.511[0m [32mI [0mprint_info: is_swa_any            = 0
[34m0.01.086.511[0m [32mI [0mprint_info: n_embd_head_k         = 256
[34m0.01.086.511[0m [32mI [0mprint_info: n_embd_head_v         = 256
[34m0.01.086.512[0m [32mI [0mprint_info: n_gqa                 = 6
[34m0.01.086.512[0m [32mI [0mprint_info: n_embd_k_gqa          = 1024
[34m0.01.086.513[0m [32mI [0mprint_info: n_embd_v_gqa          = 1024
[34m0.01.086.513[0m [32mI [0mprint_info: f_norm_eps            = 0.0e+00
[34m0.01.086.515[0m [32mI [0mprint_info: f_norm_rms_eps        = 1.0e-06
[34m0.01.086.515[0m [32mI [0mprint_info: f_clamp_kqv           = 0.0e+00
[34m0.01.086.515[0m [32mI [0mprint_info: f_max_alibi_bias      = 0.0e+00
[34m0.01.086.515[0m [32mI [0mprint_info: f_logit_scale         = 0.0e+00
[34m0.01.086.515[0m [32mI [0mprint_info: f_attn_scale          = 0.0e+00
[34m0.01.086.516[0m [32mI [0mprint_info: f_attn_value_scale    = 0.0000
[34m0.01.086.516[0m [32mI [0mprint_info: n_ff                  = 17408
[34m0.01.086.516[0m [32mI [0mprint_info: n_expert              = 0
[34m0.01.086.516[0m [32mI [0mprint_info: n_expert_used         = 0
[34m0.01.086.516[0m [32mI [0mprint_info: n_expert_groups       = 0
[34m0.01.086.517[0m [32mI [0mprint_info: n_group_used          = 0
[34m0.01.086.517[0m [32mI [0mprint_info: causal attn           = 1
[34m0.01.086.517[0m [32mI [0mprint_info: pooling type          = -1
[34m0.01.086.517[0m [32mI [0mprint_info: rope type             = 40
[34m0.01.086.517[0m [32mI [0mprint_info: rope scaling          = linear
[34m0.01.086.518[0m [32mI [0mprint_info: freq_base_train       = 10000000.0
[34m0.01.086.518[0m [32mI [0mprint_info: freq_scale_train      = 1
[34m0.01.086.519[0m [32mI [0mprint_info: n_ctx_orig_yarn       = 262144
[34m0.01.086.519[0m [32mI [0mprint_info: rope_yarn_log_mul     = 0.0000
[34m0.01.086.519[0m [32mI [0mprint_info: rope_finetuned        = unknown
[34m0.01.086.519[0m [32mI [0mprint_info: mrope sections        = [11, 11, 10, 0]
[34m0.01.086.519[0m [32mI [0mprint_info: ssm_d_conv            = 4
[34m0.01.086.519[0m [32mI [0mprint_info: ssm_d_inner           = 6144
[34m0.01.086.519[0m [32mI [0mprint_info: ssm_d_state           = 128
[34m0.01.086.520[0m [32mI [0mprint_info: ssm_dt_rank           = 48
[34m0.01.086.520[0m [32mI [0mprint_info: ssm_n_group           = 16
[34m0.01.086.520[0m [32mI [0mprint_info: ssm_dt_b_c_rms        = 0
[34m0.01.086.520[0m [32mI [0mprint_info: model type            = 27B
[34m0.01.086.521[0m [32mI [0mprint_info: model params          = 27.32 B
[34m0.01.086.521[0m [32mI [0mprint_info: general.name          = Qwen3.6-27B
[34m0.01.086.522[0m [32mI [0mprint_info: vocab type            = BPE
[34m0.01.086.522[0m [32mI [0mprint_info: n_vocab               = 248320
[34m0.01.086.522[0m [32mI [0mprint_info: n_merges              = 247587
[34m0.01.086.522[0m [32mI [0mprint_info: BOS token             = 248044 '<|endoftext|>'
[34m0.01.086.523[0m [32mI [0mprint_info: EOS token             = 248046 '<|im_end|>'
[34m0.01.086.523[0m [32mI [0mprint_info: EOT token             = 248046 '<|im_end|>'
[34m0.01.086.523[0m [32mI [0mprint_info: PAD token             = 248055 '<|vision_pad|>'
[34m0.01.086.523[0m [32mI [0mprint_info: LF token              = 198 'Ċ'
[34m0.01.086.523[0m [32mI [0mprint_info: FIM PRE token         = 248060 '<|fim_prefix|>'
[34m0.01.086.523[0m [32mI [0mprint_info: FIM SUF token         = 248062 '<|fim_suffix|>'
[34m0.01.086.523[0m [32mI [0mprint_info: FIM MID token         = 248061 '<|fim_middle|>'
[34m0.01.086.524[0m [32mI [0mprint_info: FIM PAD token         = 248063 '<|fim_pad|>'
[34m0.01.086.524[0m [32mI [0mprint_info: FIM REP token         = 248064 '<|repo_name|>'
[34m0.01.086.524[0m [32mI [0mprint_info: FIM SEP token         = 248065 '<|file_sep|>'
[34m0.01.086.524[0m [32mI [0mprint_info: EOG token             = 248044 '<|endoftext|>'
[34m0.01.086.524[0m [32mI [0mprint_info: EOG token             = 248046 '<|im_end|>'
[34m0.01.086.524[0m [32mI [0mprint_info: EOG token             = 248063 '<|fim_pad|>'
[34m0.01.086.524[0m [32mI [0mprint_info: EOG token             = 248064 '<|repo_name|>'
[34m0.01.086.524[0m [32mI [0mprint_info: EOG token             = 248065 '<|file_sep|>'
[34m0.01.086.525[0m [32mI [0mprint_info: max token length      = 256
[34m0.01.086.525[0m [32mI [0mload_tensors: loading model tensors, this can take a while... (mmap = true, direct_io = false)
[34m0.01.086.578[0m [33mD load_tensors: layer   0 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.579[0m [33mD load_tensors: layer   1 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.579[0m [33mD load_tensors: layer   2 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.579[0m [33mD load_tensors: layer   3 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.579[0m [33mD load_tensors: layer   4 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.579[0m [33mD load_tensors: layer   5 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.580[0m [33mD load_tensors: layer   6 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.580[0m [33mD load_tensors: layer   7 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.580[0m [33mD load_tensors: layer   8 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.580[0m [33mD load_tensors: layer   9 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.580[0m [33mD load_tensors: layer  10 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.580[0m [33mD load_tensors: layer  11 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.580[0m [33mD load_tensors: layer  12 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.580[0m [33mD load_tensors: layer  13 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.580[0m [33mD load_tensors: layer  14 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.581[0m [33mD load_tensors: layer  15 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.581[0m [33mD load_tensors: layer  16 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.581[0m [33mD load_tensors: layer  17 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.581[0m [33mD load_tensors: layer  18 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.581[0m [33mD load_tensors: layer  19 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.581[0m [33mD load_tensors: layer  20 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  21 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  22 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  23 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  24 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  25 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  26 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  27 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  28 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  29 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.582[0m [33mD load_tensors: layer  30 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.583[0m [33mD load_tensors: layer  31 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.583[0m [33mD load_tensors: layer  32 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.583[0m [33mD load_tensors: layer  33 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.583[0m [33mD load_tensors: layer  34 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.583[0m [33mD load_tensors: layer  35 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.583[0m [33mD load_tensors: layer  36 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.583[0m [33mD load_tensors: layer  37 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.583[0m [33mD load_tensors: layer  38 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.583[0m [33mD load_tensors: layer  39 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  40 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  41 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  42 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  43 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  44 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  45 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  46 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  47 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  48 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.584[0m [33mD load_tensors: layer  49 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.585[0m [33mD load_tensors: layer  50 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.585[0m [33mD load_tensors: layer  51 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.585[0m [33mD load_tensors: layer  52 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.585[0m [33mD load_tensors: layer  53 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.585[0m [33mD load_tensors: layer  54 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.585[0m [33mD load_tensors: layer  55 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.585[0m [33mD load_tensors: layer  56 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.585[0m [33mD load_tensors: layer  57 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.585[0m [33mD load_tensors: layer  58 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.586[0m [33mD load_tensors: layer  59 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.586[0m [33mD load_tensors: layer  60 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.586[0m [33mD load_tensors: layer  61 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.586[0m [33mD load_tensors: layer  62 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.586[0m [33mD load_tensors: layer  63 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.586[0m [33mD load_tensors: layer  64 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.586[0m [33mD load_tensors: layer  65 assigned to device SYCL0, is_swa = 0
[0m[34m0.01.086.607[0m [33mD create_tensor: loading tensor token_embd.weight
[0m[34m0.01.086.649[0m [33mD create_tensor: loading tensor output_norm.weight
[0m[34m0.01.086.652[0m [33mD create_tensor: loading tensor output.weight
[0m[34m0.01.086.655[0m [33mD create_tensor: loading tensor blk.0.attn_norm.weight
[0m[34m0.01.086.659[0m [33mD create_tensor: loading tensor blk.0.post_attention_norm.weight
[0m[34m0.01.086.662[0m [33mD create_tensor: loading tensor blk.0.attn_qkv.weight
[0m[34m0.01.086.664[0m [33mD create_tensor: loading tensor blk.0.attn_gate.weight
[0m[34m0.01.086.668[0m [33mD create_tensor: loading tensor blk.0.ssm_conv1d.weight
[0m[34m0.01.086.671[0m [33mD create_tensor: loading tensor blk.0.ssm_dt.bias
[0m[34m0.01.086.674[0m [33mD create_tensor: loading tensor blk.0.ssm_a
[0m[34m0.01.086.676[0m [33mD create_tensor: loading tensor blk.0.ssm_beta.weight
[0m[34m0.01.086.679[0m [33mD create_tensor: loading tensor blk.0.ssm_alpha.weight
[0m[34m0.01.086.681[0m [33mD create_tensor: loading tensor blk.0.ssm_norm.weight
[0m[34m0.01.086.684[0m [33mD create_tensor: loading tensor blk.0.ssm_out.weight
[0m[34m0.01.086.687[0m [33mD create_tensor: loading tensor blk.0.ffn_gate.weight
[0m[34m0.01.086.689[0m [33mD create_tensor: loading tensor blk.0.ffn_down.weight
[0m[34m0.01.086.692[0m [33mD create_tensor: loading tensor blk.0.ffn_up.weight
[0m[34m0.01.086.695[0m [33mD create_tensor: loading tensor blk.1.attn_norm.weight
[0m[34m0.01.086.698[0m [33mD create_tensor: loading tensor blk.1.post_attention_norm.weight
[0m[34m0.01.086.701[0m [33mD create_tensor: loading tensor blk.1.attn_qkv.weight
[0m[34m0.01.086.703[0m [33mD create_tensor: loading tensor blk.1.attn_gate.weight
[0m[34m0.01.086.707[0m [33mD create_tensor: loading tensor blk.1.ssm_conv1d.weight
[0m[34m0.01.086.709[0m [33mD create_tensor: loading tensor blk.1.ssm_dt.bias
[0m[34m0.01.086.712[0m [33mD create_tensor: loading tensor blk.1.ssm_a
[0m[34m0.01.086.714[0m [33mD create_tensor: loading tensor blk.1.ssm_beta.weight
[0m[34m0.01.086.716[0m [33mD create_tensor: loading tensor blk.1.ssm_alpha.weight
[0m[34m0.01.086.719[0m [33mD create_tensor: loading tensor blk.1.ssm_norm.weight
[0m[34m0.01.086.721[0m [33mD create_tensor: loading tensor blk.1.ssm_out.weight
[0m[34m0.01.086.724[0m [33mD create_tensor: loading tensor blk.1.ffn_gate.weight
[0m[34m0.01.086.727[0m [33mD create_tensor: loading tensor blk.1.ffn_down.weight
[0m[34m0.01.086.729[0m [33mD create_tensor: loading tensor blk.1.ffn_up.weight
[0m[34m0.01.086.733[0m [33mD create_tensor: loading tensor blk.2.attn_norm.weight
[0m[34m0.01.086.736[0m [33mD create_tensor: loading tensor blk.2.post_attention_norm.weight
[0m[34m0.01.086.738[0m [33mD create_tensor: loading tensor blk.2.attn_qkv.weight
[0m[34m0.01.086.741[0m [33mD create_tensor: loading tensor blk.2.attn_gate.weight
[0m[34m0.01.086.744[0m [33mD create_tensor: loading tensor blk.2.ssm_conv1d.weight
[0m[34m0.01.086.746[0m [33mD create_tensor: loading tensor blk.2.ssm_dt.bias
[0m[34m0.01.086.749[0m [33mD create_tensor: loading tensor blk.2.ssm_a
[0m[34m0.01.086.751[0m [33mD create_tensor: loading tensor blk.2.ssm_beta.weight
[0m[34m0.01.086.754[0m [33mD create_tensor: loading tensor blk.2.ssm_alpha.weight
[0m[34m0.01.086.757[0m [33mD create_tensor: loading tensor blk.2.ssm_norm.weight
[0m[34m0.01.086.759[0m [33mD create_tensor: loading tensor blk.2.ssm_out.weight
[0m[34m0.01.086.762[0m [33mD create_tensor: loading tensor blk.2.ffn_gate.weight
[0m[34m0.01.086.764[0m [33mD create_tensor: loading tensor blk.2.ffn_down.weight
[0m[34m0.01.086.767[0m [33mD create_tensor: loading tensor blk.2.ffn_up.weight
[0m[34m0.01.086.770[0m [33mD create_tensor: loading tensor blk.3.attn_norm.weight
[0m[34m0.01.086.773[0m [33mD create_tensor: loading tensor blk.3.post_attention_norm.weight
[0m[34m0.01.086.777[0m [33mD create_tensor: loading tensor blk.3.attn_q.weight
[0m[34m0.01.086.779[0m [33mD create_tensor: loading tensor blk.3.attn_k.weight
[0m[34m0.01.086.782[0m [33mD create_tensor: loading tensor blk.3.attn_v.weight
[0m[34m0.01.086.788[0m [33mD create_tensor: loading tensor blk.3.attn_output.weight
[0m[34m0.01.086.790[0m [33mD create_tensor: loading tensor blk.3.attn_q_norm.weight
[0m[34m0.01.086.793[0m [33mD create_tensor: loading tensor blk.3.attn_k_norm.weight
[0m[34m0.01.086.796[0m [33mD create_tensor: loading tensor blk.3.ffn_gate.weight
[0m[34m0.01.086.798[0m [33mD create_tensor: loading tensor blk.3.ffn_down.weight
[0m[34m0.01.086.800[0m [33mD create_tensor: loading tensor blk.3.ffn_up.weight
[0m[34m0.01.086.803[0m [33mD create_tensor: loading tensor blk.4.attn_norm.weight
[0m[34m0.01.086.806[0m [33mD create_tensor: loading tensor blk.4.post_attention_norm.weight
[0m[34m0.01.086.808[0m [33mD create_tensor: loading tensor blk.4.attn_qkv.weight
[0m[34m0.01.086.811[0m [33mD create_tensor: loading tensor blk.4.attn_gate.weight
[0m[34m0.01.086.814[0m [33mD create_tensor: loading tensor blk.4.ssm_conv1d.weight
[0m[34m0.01.086.817[0m [33mD create_tensor: loading tensor blk.4.ssm_dt.bias
[0m[34m0.01.086.819[0m [33mD create_tensor: loading tensor blk.4.ssm_a
[0m[34m0.01.086.822[0m [33mD create_tensor: loading tensor blk.4.ssm_beta.weight
[0m[34m0.01.086.824[0m [33mD create_tensor: loading tensor blk.4.ssm_alpha.weight
[0m[34m0.01.086.827[0m [33mD create_tensor: loading tensor blk.4.ssm_norm.weight
[0m[34m0.01.086.829[0m [33mD create_tensor: loading tensor blk.4.ssm_out.weight
[0m[34m0.01.086.832[0m [33mD create_tensor: loading tensor blk.4.ffn_gate.weight
[0m[34m0.01.086.834[0m [33mD create_tensor: loading tensor blk.4.ffn_down.weight
[0m[34m0.01.086.837[0m [33mD create_tensor: loading tensor blk.4.ffn_up.weight
[0m[34m0.01.086.839[0m [33mD create_tensor: loading tensor blk.5.attn_norm.weight
[0m[34m0.01.086.842[0m [33mD create_tensor: loading tensor blk.5.post_attention_norm.weight
[0m[34m0.01.086.844[0m [33mD create_tensor: loading tensor blk.5.attn_qkv.weight
[0m[34m0.01.086.847[0m [33mD create_tensor: loading tensor blk.5.attn_gate.weight
[0m[34m0.01.086.849[0m [33mD create_tensor: loading tensor blk.5.ssm_conv1d.weight
[0m[34m0.01.086.852[0m [33mD create_tensor: loading tensor blk.5.ssm_dt.bias
[0m[34m0.01.086.854[0m [33mD create_tensor: loading tensor blk.5.ssm_a
[0m[34m0.01.086.857[0m [33mD create_tensor: loading tensor blk.5.ssm_beta.weight
[0m[34m0.01.086.859[0m [33mD create_tensor: loading tensor blk.5.ssm_alpha.weight
[0m[34m0.01.086.862[0m [33mD create_tensor: loading tensor blk.5.ssm_norm.weight
[0m[34m0.01.086.864[0m [33mD create_tensor: loading tensor blk.5.ssm_out.weight
[0m[34m0.01.086.867[0m [33mD create_tensor: loading tensor blk.5.ffn_gate.weight
[0m[34m0.01.086.869[0m [33mD create_tensor: loading tensor blk.5.ffn_down.weight
[0m[34m0.01.086.872[0m [33mD create_tensor: loading tensor blk.5.ffn_up.weight
[0m[34m0.01.086.875[0m [33mD create_tensor: loading tensor blk.6.attn_norm.weight
[0m[34m0.01.086.877[0m [33mD create_tensor: loading tensor blk.6.post_attention_norm.weight
[0m[34m0.01.086.880[0m [33mD create_tensor: loading tensor blk.6.attn_qkv.weight
[0m[34m0.01.086.882[0m [33mD create_tensor: loading tensor blk.6.attn_gate.weight
[0m[34m0.01.086.885[0m [33mD create_tensor: loading tensor blk.6.ssm_conv1d.weight
[0m[34m0.01.086.887[0m [33mD create_tensor: loading tensor blk.6.ssm_dt.bias
[0m[34m0.01.086.890[0m [33mD create_tensor: loading tensor blk.6.ssm_a
[0m[34m0.01.086.892[0m [33mD create_tensor: loading tensor blk.6.ssm_beta.weight
[0m[34m0.01.086.895[0m [33mD create_tensor: loading tensor blk.6.ssm_alpha.weight
[0m[34m0.01.086.897[0m [33mD create_tensor: loading tensor blk.6.ssm_norm.weight
[0m[34m0.01.086.900[0m [33mD create_tensor: loading tensor blk.6.ssm_out.weight
[0m[34m0.01.086.902[0m [33mD create_tensor: loading tensor blk.6.ffn_gate.weight
[0m[34m0.01.086.905[0m [33mD create_tensor: loading tensor blk.6.ffn_down.weight
[0m[34m0.01.086.907[0m [33mD create_tensor: loading tensor blk.6.ffn_up.weight
[0m[34m0.01.086.910[0m [33mD create_tensor: loading tensor blk.7.attn_norm.weight
[0m[34m0.01.086.912[0m [33mD create_tensor: loading tensor blk.7.post_attention_norm.weight
[0m[34m0.01.086.916[0m [33mD create_tensor: loading tensor blk.7.attn_q.weight
[0m[34m0.01.086.919[0m [33mD create_tensor: loading tensor blk.7.attn_k.weight
[0m[34m0.01.086.921[0m [33mD create_tensor: loading tensor blk.7.attn_v.weight
[0m[34m0.01.086.927[0m [33mD create_tensor: loading tensor blk.7.attn_output.weight
[0m[34m0.01.086.929[0m [33mD create_tensor: loading tensor blk.7.attn_q_norm.weight
[0m[34m0.01.086.932[0m [33mD create_tensor: loading tensor blk.7.attn_k_norm.weight
[0m[34m0.01.086.934[0m [33mD create_tensor: loading tensor blk.7.ffn_gate.weight
[0m[34m0.01.086.937[0m [33mD create_tensor: loading tensor blk.7.ffn_down.weight
[0m[34m0.01.086.940[0m [33mD create_tensor: loading tensor blk.7.ffn_up.weight
[0m[34m0.01.086.942[0m [33mD create_tensor: loading tensor blk.8.attn_norm.weight
[0m[34m0.01.086.945[0m [33mD create_tensor: loading tensor blk.8.post_attention_norm.weight
[0m[34m0.01.086.948[0m [33mD create_tensor: loading tensor blk.8.attn_qkv.weight
[0m[34m0.01.086.950[0m [33mD create_tensor: loading tensor blk.8.attn_gate.weight
[0m[34m0.01.086.953[0m [33mD create_tensor: loading tensor blk.8.ssm_conv1d.weight
[0m[34m0.01.086.956[0m [33mD create_tensor: loading tensor blk.8.ssm_dt.bias
[0m[34m0.01.086.958[0m [33mD create_tensor: loading tensor blk.8.ssm_a
[0m[34m0.01.086.960[0m [33mD create_tensor: loading tensor blk.8.ssm_beta.weight
[0m[34m0.01.086.963[0m [33mD create_tensor: loading tensor blk.8.ssm_alpha.weight
[0m[34m0.01.086.965[0m [33mD create_tensor: loading tensor blk.8.ssm_norm.weight
[0m[34m0.01.086.968[0m [33mD create_tensor: loading tensor blk.8.ssm_out.weight
[0m[34m0.01.086.970[0m [33mD create_tensor: loading tensor blk.8.ffn_gate.weight
[0m[34m0.01.086.973[0m [33mD create_tensor: loading tensor blk.8.ffn_down.weight
[0m[34m0.01.086.975[0m [33mD create_tensor: loading tensor blk.8.ffn_up.weight
[0m[34m0.01.086.978[0m [33mD create_tensor: loading tensor blk.9.attn_norm.weight
[0m[34m0.01.086.981[0m [33mD create_tensor: loading tensor blk.9.post_attention_norm.weight
[0m[34m0.01.086.983[0m [33mD create_tensor: loading tensor blk.9.attn_qkv.weight
[0m[34m0.01.086.986[0m [33mD create_tensor: loading tensor blk.9.attn_gate.weight
[0m[34m0.01.086.988[0m [33mD create_tensor: loading tensor blk.9.ssm_conv1d.weight
[0m[34m0.01.086.991[0m [33mD create_tensor: loading tensor blk.9.ssm_dt.bias
[0m[34m0.01.086.993[0m [33mD create_tensor: loading tensor blk.9.ssm_a
[0m[34m0.01.086.996[0m [33mD create_tensor: loading tensor blk.9.ssm_beta.weight
[0m[34m0.01.086.998[0m [33mD create_tensor: loading tensor blk.9.ssm_alpha.weight
[0m[34m0.01.087.001[0m [33mD create_tensor: loading tensor blk.9.ssm_norm.weight
[0m[34m0.01.087.004[0m [33mD create_tensor: loading tensor blk.9.ssm_out.weight
[0m[34m0.01.087.006[0m [33mD create_tensor: loading tensor blk.9.ffn_gate.weight
[0m[34m0.01.087.008[0m [33mD create_tensor: loading tensor blk.9.ffn_down.weight
[0m[34m0.01.087.011[0m [33mD create_tensor: loading tensor blk.9.ffn_up.weight
[0m[34m0.01.087.013[0m [33mD create_tensor: loading tensor blk.10.attn_norm.weight
[0m[34m0.01.087.016[0m [33mD create_tensor: loading tensor blk.10.post_attention_norm.weight
[0m[34m0.01.087.019[0m [33mD create_tensor: loading tensor blk.10.attn_qkv.weight
[0m[34m0.01.087.022[0m [33mD create_tensor: loading tensor blk.10.attn_gate.weight
[0m[34m0.01.087.025[0m [33mD create_tensor: loading tensor blk.10.ssm_conv1d.weight
[0m[34m0.01.087.027[0m [33mD create_tensor: loading tensor blk.10.ssm_dt.bias
[0m[34m0.01.087.030[0m [33mD create_tensor: loading tensor blk.10.ssm_a
[0m[34m0.01.087.032[0m [33mD create_tensor: loading tensor blk.10.ssm_beta.weight
[0m[34m0.01.087.035[0m [33mD create_tensor: loading tensor blk.10.ssm_alpha.weight
[0m[34m0.01.087.037[0m [33mD create_tensor: loading tensor blk.10.ssm_norm.weight
[0m[34m0.01.087.040[0m [33mD create_tensor: loading tensor blk.10.ssm_out.weight
[0m[34m0.01.087.043[0m [33mD create_tensor: loading tensor blk.10.ffn_gate.weight
[0m[34m0.01.087.046[0m [33mD create_tensor: loading tensor blk.10.ffn_down.weight
[0m[34m0.01.087.048[0m [33mD create_tensor: loading tensor blk.10.ffn_up.weight
[0m[34m0.01.087.051[0m [33mD create_tensor: loading tensor blk.11.attn_norm.weight
[0m[34m0.01.087.054[0m [33mD create_tensor: loading tensor blk.11.post_attention_norm.weight
[0m[34m0.01.087.057[0m [33mD create_tensor: loading tensor blk.11.attn_q.weight
[0m[34m0.01.087.060[0m [33mD create_tensor: loading tensor blk.11.attn_k.weight
[0m[34m0.01.087.062[0m [33mD create_tensor: loading tensor blk.11.attn_v.weight
[0m[34m0.01.087.068[0m [33mD create_tensor: loading tensor blk.11.attn_output.weight
[0m[34m0.01.087.071[0m [33mD create_tensor: loading tensor blk.11.attn_q_norm.weight
[0m[34m0.01.087.073[0m [33mD create_tensor: loading tensor blk.11.attn_k_norm.weight
[0m[34m0.01.087.076[0m [33mD create_tensor: loading tensor blk.11.ffn_gate.weight
[0m[34m0.01.087.078[0m [33mD create_tensor: loading tensor blk.11.ffn_down.weight
[0m[34m0.01.087.081[0m [33mD create_tensor: loading tensor blk.11.ffn_up.weight
[0m[34m0.01.087.084[0m [33mD create_tensor: loading tensor blk.12.attn_norm.weight
[0m[34m0.01.087.086[0m [33mD create_tensor: loading tensor blk.12.post_attention_norm.weight
[0m[34m0.01.087.089[0m [33mD create_tensor: loading tensor blk.12.attn_qkv.weight
[0m[34m0.01.087.092[0m [33mD create_tensor: loading tensor blk.12.attn_gate.weight
[0m[34m0.01.087.094[0m [33mD create_tensor: loading tensor blk.12.ssm_conv1d.weight
[0m[34m0.01.087.097[0m [33mD create_tensor: loading tensor blk.12.ssm_dt.bias
[0m[34m0.01.087.100[0m [33mD create_tensor: loading tensor blk.12.ssm_a
[0m[34m0.01.087.102[0m [33mD create_tensor: loading tensor blk.12.ssm_beta.weight
[0m[34m0.01.087.105[0m [33mD create_tensor: loading tensor blk.12.ssm_alpha.weight
[0m[34m0.01.087.107[0m [33mD create_tensor: loading tensor blk.12.ssm_norm.weight
[0m[34m0.01.087.110[0m [33mD create_tensor: loading tensor blk.12.ssm_out.weight
[0m[34m0.01.087.112[0m [33mD create_tensor: loading tensor blk.12.ffn_gate.weight
[0m[34m0.01.087.115[0m [33mD create_tensor: loading tensor blk.12.ffn_down.weight
[0m[34m0.01.087.117[0m [33mD create_tensor: loading tensor blk.12.ffn_up.weight
[0m[34m0.01.087.120[0m [33mD create_tensor: loading tensor blk.13.attn_norm.weight
[0m[34m0.01.087.123[0m [33mD create_tensor: loading tensor blk.13.post_attention_norm.weight
[0m[34m0.01.087.125[0m [33mD create_tensor: loading tensor blk.13.attn_qkv.weight
[0m[34m0.01.087.128[0m [33mD create_tensor: loading tensor blk.13.attn_gate.weight
[0m[34m0.01.087.131[0m [33mD create_tensor: loading tensor blk.13.ssm_conv1d.weight
[0m[34m0.01.087.133[0m [33mD create_tensor: loading tensor blk.13.ssm_dt.bias
[0m[34m0.01.087.136[0m [33mD create_tensor: loading tensor blk.13.ssm_a
[0m[34m0.01.087.138[0m [33mD create_tensor: loading tensor blk.13.ssm_beta.weight
[0m[34m0.01.087.141[0m [33mD create_tensor: loading tensor blk.13.ssm_alpha.weight
[0m[34m0.01.087.143[0m [33mD create_tensor: loading tensor blk.13.ssm_norm.weight
[0m[34m0.01.087.146[0m [33mD create_tensor: loading tensor blk.13.ssm_out.weight
[0m[34m0.01.087.148[0m [33mD create_tensor: loading tensor blk.13.ffn_gate.weight
[0m[34m0.01.087.151[0m [33mD create_tensor: loading tensor blk.13.ffn_down.weight
[0m[34m0.01.087.153[0m [33mD create_tensor: loading tensor blk.13.ffn_up.weight
[0m[34m0.01.087.156[0m [33mD create_tensor: loading tensor blk.14.attn_norm.weight
[0m[34m0.01.087.158[0m [33mD create_tensor: loading tensor blk.14.post_attention_norm.weight
[0m[34m0.01.087.161[0m [33mD create_tensor: loading tensor blk.14.attn_qkv.weight
[0m[34m0.01.087.164[0m [33mD create_tensor: loading tensor blk.14.attn_gate.weight
[0m[34m0.01.087.166[0m [33mD create_tensor: loading tensor blk.14.ssm_conv1d.weight
[0m[34m0.01.087.169[0m [33mD create_tensor: loading tensor blk.14.ssm_dt.bias
[0m[34m0.01.087.172[0m [33mD create_tensor: loading tensor blk.14.ssm_a
[0m[34m0.01.087.174[0m [33mD create_tensor: loading tensor blk.14.ssm_beta.weight
[0m[34m0.01.087.177[0m [33mD create_tensor: loading tensor blk.14.ssm_alpha.weight
[0m[34m0.01.087.179[0m [33mD create_tensor: loading tensor blk.14.ssm_norm.weight
[0m[34m0.01.087.181[0m [33mD create_tensor: loading tensor blk.14.ssm_out.weight
[0m[34m0.01.087.184[0m [33mD create_tensor: loading tensor blk.14.ffn_gate.weight
[0m[34m0.01.087.186[0m [33mD create_tensor: loading tensor blk.14.ffn_down.weight
[0m[34m0.01.087.189[0m [33mD create_tensor: loading tensor blk.14.ffn_up.weight
[0m[34m0.01.087.192[0m [33mD create_tensor: loading tensor blk.15.attn_norm.weight
[0m[34m0.01.087.194[0m [33mD create_tensor: loading tensor blk.15.post_attention_norm.weight
[0m[34m0.01.087.198[0m [33mD create_tensor: loading tensor blk.15.attn_q.weight
[0m[34m0.01.087.202[0m [33mD create_tensor: loading tensor blk.15.attn_k.weight
[0m[34m0.01.087.205[0m [33mD create_tensor: loading tensor blk.15.attn_v.weight
[0m[34m0.01.087.210[0m [33mD create_tensor: loading tensor blk.15.attn_output.weight
[0m[34m0.01.087.213[0m [33mD create_tensor: loading tensor blk.15.attn_q_norm.weight
[0m[34m0.01.087.215[0m [33mD create_tensor: loading tensor blk.15.attn_k_norm.weight
[0m[34m0.01.087.218[0m [33mD create_tensor: loading tensor blk.15.ffn_gate.weight
[0m[34m0.01.087.220[0m [33mD create_tensor: loading tensor blk.15.ffn_down.weight
[0m[34m0.01.087.223[0m [33mD create_tensor: loading tensor blk.15.ffn_up.weight
[0m[34m0.01.087.226[0m [33mD create_tensor: loading tensor blk.16.attn_norm.weight
[0m[34m0.01.087.229[0m [33mD create_tensor: loading tensor blk.16.post_attention_norm.weight
[0m[34m0.01.087.231[0m [33mD create_tensor: loading tensor blk.16.attn_qkv.weight
[0m[34m0.01.087.234[0m [33mD create_tensor: loading tensor blk.16.attn_gate.weight
[0m[34m0.01.087.237[0m [33mD create_tensor: loading tensor blk.16.ssm_conv1d.weight
[0m[34m0.01.087.239[0m [33mD create_tensor: loading tensor blk.16.ssm_dt.bias
[0m[34m0.01.087.242[0m [33mD create_tensor: loading tensor blk.16.ssm_a
[0m[34m0.01.087.244[0m [33mD create_tensor: loading tensor blk.16.ssm_beta.weight
[0m[34m0.01.087.247[0m [33mD create_tensor: loading tensor blk.16.ssm_alpha.weight
[0m[34m0.01.087.249[0m [33mD create_tensor: loading tensor blk.16.ssm_norm.weight
[0m[34m0.01.087.252[0m [33mD create_tensor: loading tensor blk.16.ssm_out.weight
[0m[34m0.01.087.255[0m [33mD create_tensor: loading tensor blk.16.ffn_gate.weight
[0m[34m0.01.087.257[0m [33mD create_tensor: loading tensor blk.16.ffn_down.weight
[0m[34m0.01.087.260[0m [33mD create_tensor: loading tensor blk.16.ffn_up.weight
[0m[34m0.01.087.262[0m [33mD create_tensor: loading tensor blk.17.attn_norm.weight
[0m[34m0.01.087.265[0m [33mD create_tensor: loading tensor blk.17.post_attention_norm.weight
[0m[34m0.01.087.268[0m [33mD create_tensor: loading tensor blk.17.attn_qkv.weight
[0m[34m0.01.087.270[0m [33mD create_tensor: loading tensor blk.17.attn_gate.weight
[0m[34m0.01.087.273[0m [33mD create_tensor: loading tensor blk.17.ssm_conv1d.weight
[0m[34m0.01.087.275[0m [33mD create_tensor: loading tensor blk.17.ssm_dt.bias
[0m[34m0.01.087.278[0m [33mD create_tensor: loading tensor blk.17.ssm_a
[0m[34m0.01.087.280[0m [33mD create_tensor: loading tensor blk.17.ssm_beta.weight
[0m[34m0.01.087.283[0m [33mD create_tensor: loading tensor blk.17.ssm_alpha.weight
[0m[34m0.01.087.285[0m [33mD create_tensor: loading tensor blk.17.ssm_norm.weight
[0m[34m0.01.087.288[0m [33mD create_tensor: loading tensor blk.17.ssm_out.weight
[0m[34m0.01.087.290[0m [33mD create_tensor: loading tensor blk.17.ffn_gate.weight
[0m[34m0.01.087.293[0m [33mD create_tensor: loading tensor blk.17.ffn_down.weight
[0m[34m0.01.087.295[0m [33mD create_tensor: loading tensor blk.17.ffn_up.weight
[0m[34m0.01.087.298[0m [33mD create_tensor: loading tensor blk.18.attn_norm.weight
[0m[34m0.01.087.301[0m [33mD create_tensor: loading tensor blk.18.post_attention_norm.weight
[0m[34m0.01.087.303[0m [33mD create_tensor: loading tensor blk.18.attn_qkv.weight
[0m[34m0.01.087.306[0m [33mD create_tensor: loading tensor blk.18.attn_gate.weight
[0m[34m0.01.087.308[0m [33mD create_tensor: loading tensor blk.18.ssm_conv1d.weight
[0m[34m0.01.087.311[0m [33mD create_tensor: loading tensor blk.18.ssm_dt.bias
[0m[34m0.01.087.313[0m [33mD create_tensor: loading tensor blk.18.ssm_a
[0m[34m0.01.087.315[0m [33mD create_tensor: loading tensor blk.18.ssm_beta.weight
[0m[34m0.01.087.318[0m [33mD create_tensor: loading tensor blk.18.ssm_alpha.weight
[0m[34m0.01.087.320[0m [33mD create_tensor: loading tensor blk.18.ssm_norm.weight
[0m[34m0.01.087.323[0m [33mD create_tensor: loading tensor blk.18.ssm_out.weight
[0m[34m0.01.087.326[0m [33mD create_tensor: loading tensor blk.18.ffn_gate.weight
[0m[34m0.01.087.328[0m [33mD create_tensor: loading tensor blk.18.ffn_down.weight
[0m[34m0.01.087.331[0m [33mD create_tensor: loading tensor blk.18.ffn_up.weight
[0m[34m0.01.087.333[0m [33mD create_tensor: loading tensor blk.19.attn_norm.weight
[0m[34m0.01.087.336[0m [33mD create_tensor: loading tensor blk.19.post_attention_norm.weight
[0m[34m0.01.087.339[0m [33mD create_tensor: loading tensor blk.19.attn_q.weight
[0m[34m0.01.087.342[0m [33mD create_tensor: loading tensor blk.19.attn_k.weight
[0m[34m0.01.087.344[0m [33mD create_tensor: loading tensor blk.19.attn_v.weight
[0m[34m0.01.087.349[0m [33mD create_tensor: loading tensor blk.19.attn_output.weight
[0m[34m0.01.087.352[0m [33mD create_tensor: loading tensor blk.19.attn_q_norm.weight
[0m[34m0.01.087.354[0m [33mD create_tensor: loading tensor blk.19.attn_k_norm.weight
[0m[34m0.01.087.357[0m [33mD create_tensor: loading tensor blk.19.ffn_gate.weight
[0m[34m0.01.087.359[0m [33mD create_tensor: loading tensor blk.19.ffn_down.weight
[0m[34m0.01.087.362[0m [33mD create_tensor: loading tensor blk.19.ffn_up.weight
[0m[34m0.01.087.364[0m [33mD create_tensor: loading tensor blk.20.attn_norm.weight
[0m[34m0.01.087.367[0m [33mD create_tensor: loading tensor blk.20.post_attention_norm.weight
[0m[34m0.01.087.369[0m [33mD create_tensor: loading tensor blk.20.attn_qkv.weight
[0m[34m0.01.087.372[0m [33mD create_tensor: loading tensor blk.20.attn_gate.weight
[0m[34m0.01.087.374[0m [33mD create_tensor: loading tensor blk.20.ssm_conv1d.weight
[0m[34m0.01.087.377[0m [33mD create_tensor: loading tensor blk.20.ssm_dt.bias
[0m[34m0.01.087.379[0m [33mD create_tensor: loading tensor blk.20.ssm_a
[0m[34m0.01.087.382[0m [33mD create_tensor: loading tensor blk.20.ssm_beta.weight
[0m[34m0.01.087.384[0m [33mD create_tensor: loading tensor blk.20.ssm_alpha.weight
[0m[34m0.01.087.387[0m [33mD create_tensor: loading tensor blk.20.ssm_norm.weight
[0m[34m0.01.087.389[0m [33mD create_tensor: loading tensor blk.20.ssm_out.weight
[0m[34m0.01.087.391[0m [33mD create_tensor: loading tensor blk.20.ffn_gate.weight
[0m[34m0.01.087.394[0m [33mD create_tensor: loading tensor blk.20.ffn_down.weight
[0m[34m0.01.087.396[0m [33mD create_tensor: loading tensor blk.20.ffn_up.weight
[0m[34m0.01.087.399[0m [33mD create_tensor: loading tensor blk.21.attn_norm.weight
[0m[34m0.01.087.402[0m [33mD create_tensor: loading tensor blk.21.post_attention_norm.weight
[0m[34m0.01.087.404[0m [33mD create_tensor: loading tensor blk.21.attn_qkv.weight
[0m[34m0.01.087.407[0m [33mD create_tensor: loading tensor blk.21.attn_gate.weight
[0m[34m0.01.087.409[0m [33mD create_tensor: loading tensor blk.21.ssm_conv1d.weight
[0m[34m0.01.087.412[0m [33mD create_tensor: loading tensor blk.21.ssm_dt.bias
[0m[34m0.01.087.414[0m [33mD create_tensor: loading tensor blk.21.ssm_a
[0m[34m0.01.087.417[0m [33mD create_tensor: loading tensor blk.21.ssm_beta.weight
[0m[34m0.01.087.419[0m [33mD create_tensor: loading tensor blk.21.ssm_alpha.weight
[0m[34m0.01.087.422[0m [33mD create_tensor: loading tensor blk.21.ssm_norm.weight
[0m[34m0.01.087.424[0m [33mD create_tensor: loading tensor blk.21.ssm_out.weight
[0m[34m0.01.087.427[0m [33mD create_tensor: loading tensor blk.21.ffn_gate.weight
[0m[34m0.01.087.429[0m [33mD create_tensor: loading tensor blk.21.ffn_down.weight
[0m[34m0.01.087.432[0m [33mD create_tensor: loading tensor blk.21.ffn_up.weight
[0m[34m0.01.087.434[0m [33mD create_tensor: loading tensor blk.22.attn_norm.weight
[0m[34m0.01.087.437[0m [33mD create_tensor: loading tensor blk.22.post_attention_norm.weight
[0m[34m0.01.087.440[0m [33mD create_tensor: loading tensor blk.22.attn_qkv.weight
[0m[34m0.01.087.442[0m [33mD create_tensor: loading tensor blk.22.attn_gate.weight
[0m[34m0.01.087.445[0m [33mD create_tensor: loading tensor blk.22.ssm_conv1d.weight
[0m[34m0.01.087.447[0m [33mD create_tensor: loading tensor blk.22.ssm_dt.bias
[0m[34m0.01.087.450[0m [33mD create_tensor: loading tensor blk.22.ssm_a
[0m[34m0.01.087.452[0m [33mD create_tensor: loading tensor blk.22.ssm_beta.weight
[0m[34m0.01.087.455[0m [33mD create_tensor: loading tensor blk.22.ssm_alpha.weight
[0m[34m0.01.087.457[0m [33mD create_tensor: loading tensor blk.22.ssm_norm.weight
[0m[34m0.01.087.460[0m [33mD create_tensor: loading tensor blk.22.ssm_out.weight
[0m[34m0.01.087.462[0m [33mD create_tensor: loading tensor blk.22.ffn_gate.weight
[0m[34m0.01.087.465[0m [33mD create_tensor: loading tensor blk.22.ffn_down.weight
[0m[34m0.01.087.467[0m [33mD create_tensor: loading tensor blk.22.ffn_up.weight
[0m[34m0.01.087.470[0m [33mD create_tensor: loading tensor blk.23.attn_norm.weight
[0m[34m0.01.087.473[0m [33mD create_tensor: loading tensor blk.23.post_attention_norm.weight
[0m[34m0.01.087.476[0m [33mD create_tensor: loading tensor blk.23.attn_q.weight
[0m[34m0.01.087.479[0m [33mD create_tensor: loading tensor blk.23.attn_k.weight
[0m[34m0.01.087.481[0m [33mD create_tensor: loading tensor blk.23.attn_v.weight
[0m[34m0.01.087.487[0m [33mD create_tensor: loading tensor blk.23.attn_output.weight
[0m[34m0.01.087.489[0m [33mD create_tensor: loading tensor blk.23.attn_q_norm.weight
[0m[34m0.01.087.492[0m [33mD create_tensor: loading tensor blk.23.attn_k_norm.weight
[0m[34m0.01.087.494[0m [33mD create_tensor: loading tensor blk.23.ffn_gate.weight
[0m[34m0.01.087.497[0m [33mD create_tensor: loading tensor blk.23.ffn_down.weight
[0m[34m0.01.087.499[0m [33mD create_tensor: loading tensor blk.23.ffn_up.weight
[0m[34m0.01.087.502[0m [33mD create_tensor: loading tensor blk.24.attn_norm.weight
[0m[34m0.01.087.505[0m [33mD create_tensor: loading tensor blk.24.post_attention_norm.weight
[0m[34m0.01.087.507[0m [33mD create_tensor: loading tensor blk.24.attn_qkv.weight
[0m[34m0.01.087.510[0m [33mD create_tensor: loading tensor blk.24.attn_gate.weight
[0m[34m0.01.087.513[0m [33mD create_tensor: loading tensor blk.24.ssm_conv1d.weight
[0m[34m0.01.087.515[0m [33mD create_tensor: loading tensor blk.24.ssm_dt.bias
[0m[34m0.01.087.518[0m [33mD create_tensor: loading tensor blk.24.ssm_a
[0m[34m0.01.087.520[0m [33mD create_tensor: loading tensor blk.24.ssm_beta.weight
[0m[34m0.01.087.522[0m [33mD create_tensor: loading tensor blk.24.ssm_alpha.weight
[0m[34m0.01.087.525[0m [33mD create_tensor: loading tensor blk.24.ssm_norm.weight
[0m[34m0.01.087.527[0m [33mD create_tensor: loading tensor blk.24.ssm_out.weight
[0m[34m0.01.087.530[0m [33mD create_tensor: loading tensor blk.24.ffn_gate.weight
[0m[34m0.01.087.532[0m [33mD create_tensor: loading tensor blk.24.ffn_down.weight
[0m[34m0.01.087.534[0m [33mD create_tensor: loading tensor blk.24.ffn_up.weight
[0m[34m0.01.087.537[0m [33mD create_tensor: loading tensor blk.25.attn_norm.weight
[0m[34m0.01.087.540[0m [33mD create_tensor: loading tensor blk.25.post_attention_norm.weight
[0m[34m0.01.087.546[0m [33mD create_tensor: loading tensor blk.25.attn_qkv.weight
[0m[34m0.01.087.549[0m [33mD create_tensor: loading tensor blk.25.attn_gate.weight
[0m[34m0.01.087.552[0m [33mD create_tensor: loading tensor blk.25.ssm_conv1d.weight
[0m[34m0.01.087.555[0m [33mD create_tensor: loading tensor blk.25.ssm_dt.bias
[0m[34m0.01.087.557[0m [33mD create_tensor: loading tensor blk.25.ssm_a
[0m[34m0.01.087.559[0m [33mD create_tensor: loading tensor blk.25.ssm_beta.weight
[0m[34m0.01.087.562[0m [33mD create_tensor: loading tensor blk.25.ssm_alpha.weight
[0m[34m0.01.087.564[0m [33mD create_tensor: loading tensor blk.25.ssm_norm.weight
[0m[34m0.01.087.567[0m [33mD create_tensor: loading tensor blk.25.ssm_out.weight
[0m[34m0.01.087.569[0m [33mD create_tensor: loading tensor blk.25.ffn_gate.weight
[0m[34m0.01.087.572[0m [33mD create_tensor: loading tensor blk.25.ffn_down.weight
[0m[34m0.01.087.574[0m [33mD create_tensor: loading tensor blk.25.ffn_up.weight
[0m[34m0.01.087.577[0m [33mD create_tensor: loading tensor blk.26.attn_norm.weight
[0m[34m0.01.087.580[0m [33mD create_tensor: loading tensor blk.26.post_attention_norm.weight
[0m[34m0.01.087.582[0m [33mD create_tensor: loading tensor blk.26.attn_qkv.weight
[0m[34m0.01.087.585[0m [33mD create_tensor: loading tensor blk.26.attn_gate.weight
[0m[34m0.01.087.587[0m [33mD create_tensor: loading tensor blk.26.ssm_conv1d.weight
[0m[34m0.01.087.590[0m [33mD create_tensor: loading tensor blk.26.ssm_dt.bias
[0m[34m0.01.087.592[0m [33mD create_tensor: loading tensor blk.26.ssm_a
[0m[34m0.01.087.595[0m [33mD create_tensor: loading tensor blk.26.ssm_beta.weight
[0m[34m0.01.087.598[0m [33mD create_tensor: loading tensor blk.26.ssm_alpha.weight
[0m[34m0.01.087.600[0m [33mD create_tensor: loading tensor blk.26.ssm_norm.weight
[0m[34m0.01.087.603[0m [33mD create_tensor: loading tensor blk.26.ssm_out.weight
[0m[34m0.01.087.605[0m [33mD create_tensor: loading tensor blk.26.ffn_gate.weight
[0m[34m0.01.087.608[0m [33mD create_tensor: loading tensor blk.26.ffn_down.weight
[0m[34m0.01.087.610[0m [33mD create_tensor: loading tensor blk.26.ffn_up.weight
[0m[34m0.01.087.613[0m [33mD create_tensor: loading tensor blk.27.attn_norm.weight
[0m[34m0.01.087.615[0m [33mD create_tensor: loading tensor blk.27.post_attention_norm.weight
[0m[34m0.01.087.619[0m [33mD create_tensor: loading tensor blk.27.attn_q.weight
[0m[34m0.01.087.621[0m [33mD create_tensor: loading tensor blk.27.attn_k.weight
[0m[34m0.01.087.624[0m [33mD create_tensor: loading tensor blk.27.attn_v.weight
[0m[34m0.01.087.629[0m [33mD create_tensor: loading tensor blk.27.attn_output.weight
[0m[34m0.01.087.632[0m [33mD create_tensor: loading tensor blk.27.attn_q_norm.weight
[0m[34m0.01.087.635[0m [33mD create_tensor: loading tensor blk.27.attn_k_norm.weight
[0m[34m0.01.087.637[0m [33mD create_tensor: loading tensor blk.27.ffn_gate.weight
[0m[34m0.01.087.640[0m [33mD create_tensor: loading tensor blk.27.ffn_down.weight
[0m[34m0.01.087.642[0m [33mD create_tensor: loading tensor blk.27.ffn_up.weight
[0m[34m0.01.087.645[0m [33mD create_tensor: loading tensor blk.28.attn_norm.weight
[0m[34m0.01.087.647[0m [33mD create_tensor: loading tensor blk.28.post_attention_norm.weight
[0m[34m0.01.087.650[0m [33mD create_tensor: loading tensor blk.28.attn_qkv.weight
[0m[34m0.01.087.653[0m [33mD create_tensor: loading tensor blk.28.attn_gate.weight
[0m[34m0.01.087.656[0m [33mD create_tensor: loading tensor blk.28.ssm_conv1d.weight
[0m[34m0.01.087.658[0m [33mD create_tensor: loading tensor blk.28.ssm_dt.bias
[0m[34m0.01.087.661[0m [33mD create_tensor: loading tensor blk.28.ssm_a
[0m[34m0.01.087.663[0m [33mD create_tensor: loading tensor blk.28.ssm_beta.weight
[0m[34m0.01.087.666[0m [33mD create_tensor: loading tensor blk.28.ssm_alpha.weight
[0m[34m0.01.087.669[0m [33mD create_tensor: loading tensor blk.28.ssm_norm.weight
[0m[34m0.01.087.672[0m [33mD create_tensor: loading tensor blk.28.ssm_out.weight
[0m[34m0.01.087.675[0m [33mD create_tensor: loading tensor blk.28.ffn_gate.weight
[0m[34m0.01.087.677[0m [33mD create_tensor: loading tensor blk.28.ffn_down.weight
[0m[34m0.01.087.680[0m [33mD create_tensor: loading tensor blk.28.ffn_up.weight
[0m[34m0.01.087.682[0m [33mD create_tensor: loading tensor blk.29.attn_norm.weight
[0m[34m0.01.087.685[0m [33mD create_tensor: loading tensor blk.29.post_attention_norm.weight
[0m[34m0.01.087.687[0m [33mD create_tensor: loading tensor blk.29.attn_qkv.weight
[0m[34m0.01.087.690[0m [33mD create_tensor: loading tensor blk.29.attn_gate.weight
[0m[34m0.01.087.692[0m [33mD create_tensor: loading tensor blk.29.ssm_conv1d.weight
[0m[34m0.01.087.695[0m [33mD create_tensor: loading tensor blk.29.ssm_dt.bias
[0m[34m0.01.087.698[0m [33mD create_tensor: loading tensor blk.29.ssm_a
[0m[34m0.01.087.700[0m [33mD create_tensor: loading tensor blk.29.ssm_beta.weight
[0m[34m0.01.087.703[0m [33mD create_tensor: loading tensor blk.29.ssm_alpha.weight
[0m[34m0.01.087.705[0m [33mD create_tensor: loading tensor blk.29.ssm_norm.weight
[0m[34m0.01.087.708[0m [33mD create_tensor: loading tensor blk.29.ssm_out.weight
[0m[34m0.01.087.710[0m [33mD create_tensor: loading tensor blk.29.ffn_gate.weight
[0m[34m0.01.087.713[0m [33mD create_tensor: loading tensor blk.29.ffn_down.weight
[0m[34m0.01.087.715[0m [33mD create_tensor: loading tensor blk.29.ffn_up.weight
[0m[34m0.01.087.718[0m [33mD create_tensor: loading tensor blk.30.attn_norm.weight
[0m[34m0.01.087.721[0m [33mD create_tensor: loading tensor blk.30.post_attention_norm.weight
[0m[34m0.01.087.733[0m [33mD create_tensor: loading tensor blk.30.attn_qkv.weight
[0m[34m0.01.087.736[0m [33mD create_tensor: loading tensor blk.30.attn_gate.weight
[0m[34m0.01.087.739[0m [33mD create_tensor: loading tensor blk.30.ssm_conv1d.weight
[0m[34m0.01.087.741[0m [33mD create_tensor: loading tensor blk.30.ssm_dt.bias
[0m[34m0.01.087.744[0m [33mD create_tensor: loading tensor blk.30.ssm_a
[0m[34m0.01.087.746[0m [33mD create_tensor: loading tensor blk.30.ssm_beta.weight
[0m[34m0.01.087.749[0m [33mD create_tensor: loading tensor blk.30.ssm_alpha.weight
[0m[34m0.01.087.751[0m [33mD create_tensor: loading tensor blk.30.ssm_norm.weight
[0m[34m0.01.087.754[0m [33mD create_tensor: loading tensor blk.30.ssm_out.weight
[0m[34m0.01.087.756[0m [33mD create_tensor: loading tensor blk.30.ffn_gate.weight
[0m[34m0.01.087.759[0m [33mD create_tensor: loading tensor blk.30.ffn_down.weight
[0m[34m0.01.087.761[0m [33mD create_tensor: loading tensor blk.30.ffn_up.weight
[0m[34m0.01.087.764[0m [33mD create_tensor: loading tensor blk.31.attn_norm.weight
[0m[34m0.01.087.767[0m [33mD create_tensor: loading tensor blk.31.post_attention_norm.weight
[0m[34m0.01.087.771[0m [33mD create_tensor: loading tensor blk.31.attn_q.weight
[0m[34m0.01.087.773[0m [33mD create_tensor: loading tensor blk.31.attn_k.weight
[0m[34m0.01.087.776[0m [33mD create_tensor: loading tensor blk.31.attn_v.weight
[0m[34m0.01.087.781[0m [33mD create_tensor: loading tensor blk.31.attn_output.weight
[0m[34m0.01.087.784[0m [33mD create_tensor: loading tensor blk.31.attn_q_norm.weight
[0m[34m0.01.087.786[0m [33mD create_tensor: loading tensor blk.31.attn_k_norm.weight
[0m[34m0.01.087.789[0m [33mD create_tensor: loading tensor blk.31.ffn_gate.weight
[0m[34m0.01.087.791[0m [33mD create_tensor: loading tensor blk.31.ffn_down.weight
[0m[34m0.01.087.794[0m [33mD create_tensor: loading tensor blk.31.ffn_up.weight
[0m[34m0.01.087.797[0m [33mD create_tensor: loading tensor blk.32.attn_norm.weight
[0m[34m0.01.087.799[0m [33mD create_tensor: loading tensor blk.32.post_attention_norm.weight
[0m[34m0.01.087.802[0m [33mD create_tensor: loading tensor blk.32.attn_qkv.weight
[0m[34m0.01.087.804[0m [33mD create_tensor: loading tensor blk.32.attn_gate.weight
[0m[34m0.01.087.807[0m [33mD create_tensor: loading tensor blk.32.ssm_conv1d.weight
[0m[34m0.01.087.810[0m [33mD create_tensor: loading tensor blk.32.ssm_dt.bias
[0m[34m0.01.087.812[0m [33mD create_tensor: loading tensor blk.32.ssm_a
[0m[34m0.01.087.815[0m [33mD create_tensor: loading tensor blk.32.ssm_beta.weight
[0m[34m0.01.087.817[0m [33mD create_tensor: loading tensor blk.32.ssm_alpha.weight
[0m[34m0.01.087.820[0m [33mD create_tensor: loading tensor blk.32.ssm_norm.weight
[0m[34m0.01.087.822[0m [33mD create_tensor: loading tensor blk.32.ssm_out.weight
[0m[34m0.01.087.825[0m [33mD create_tensor: loading tensor blk.32.ffn_gate.weight
[0m[34m0.01.087.827[0m [33mD create_tensor: loading tensor blk.32.ffn_down.weight
[0m[34m0.01.087.830[0m [33mD create_tensor: loading tensor blk.32.ffn_up.weight
[0m[34m0.01.087.832[0m [33mD create_tensor: loading tensor blk.33.attn_norm.weight
[0m[34m0.01.087.835[0m [33mD create_tensor: loading tensor blk.33.post_attention_norm.weight
[0m[34m0.01.087.838[0m [33mD create_tensor: loading tensor blk.33.attn_qkv.weight
[0m[34m0.01.087.840[0m [33mD create_tensor: loading tensor blk.33.attn_gate.weight
[0m[34m0.01.087.843[0m [33mD create_tensor: loading tensor blk.33.ssm_conv1d.weight
[0m[34m0.01.087.846[0m [33mD create_tensor: loading tensor blk.33.ssm_dt.bias
[0m[34m0.01.087.848[0m [33mD create_tensor: loading tensor blk.33.ssm_a
[0m[34m0.01.087.851[0m [33mD create_tensor: loading tensor blk.33.ssm_beta.weight
[0m[34m0.01.087.853[0m [33mD create_tensor: loading tensor blk.33.ssm_alpha.weight
[0m[34m0.01.087.856[0m [33mD create_tensor: loading tensor blk.33.ssm_norm.weight
[0m[34m0.01.087.858[0m [33mD create_tensor: loading tensor blk.33.ssm_out.weight
[0m[34m0.01.087.861[0m [33mD create_tensor: loading tensor blk.33.ffn_gate.weight
[0m[34m0.01.087.863[0m [33mD create_tensor: loading tensor blk.33.ffn_down.weight
[0m[34m0.01.087.866[0m [33mD create_tensor: loading tensor blk.33.ffn_up.weight
[0m[34m0.01.087.868[0m [33mD create_tensor: loading tensor blk.34.attn_norm.weight
[0m[34m0.01.087.871[0m [33mD create_tensor: loading tensor blk.34.post_attention_norm.weight
[0m[34m0.01.087.874[0m [33mD create_tensor: loading tensor blk.34.attn_qkv.weight
[0m[34m0.01.087.876[0m [33mD create_tensor: loading tensor blk.34.attn_gate.weight
[0m[34m0.01.087.879[0m [33mD create_tensor: loading tensor blk.34.ssm_conv1d.weight
[0m[34m0.01.087.881[0m [33mD create_tensor: loading tensor blk.34.ssm_dt.bias
[0m[34m0.01.087.884[0m [33mD create_tensor: loading tensor blk.34.ssm_a
[0m[34m0.01.087.886[0m [33mD create_tensor: loading tensor blk.34.ssm_beta.weight
[0m[34m0.01.087.889[0m [33mD create_tensor: loading tensor blk.34.ssm_alpha.weight
[0m[34m0.01.087.891[0m [33mD create_tensor: loading tensor blk.34.ssm_norm.weight
[0m[34m0.01.087.894[0m [33mD create_tensor: loading tensor blk.34.ssm_out.weight
[0m[34m0.01.087.896[0m [33mD create_tensor: loading tensor blk.34.ffn_gate.weight
[0m[34m0.01.087.899[0m [33mD create_tensor: loading tensor blk.34.ffn_down.weight
[0m[34m0.01.087.901[0m [33mD create_tensor: loading tensor blk.34.ffn_up.weight
[0m[34m0.01.087.904[0m [33mD create_tensor: loading tensor blk.35.attn_norm.weight
[0m[34m0.01.087.907[0m [33mD create_tensor: loading tensor blk.35.post_attention_norm.weight
[0m[34m0.01.087.910[0m [33mD create_tensor: loading tensor blk.35.attn_q.weight
[0m[34m0.01.087.913[0m [33mD create_tensor: loading tensor blk.35.attn_k.weight
[0m[34m0.01.087.915[0m [33mD create_tensor: loading tensor blk.35.attn_v.weight
[0m[34m0.01.087.921[0m [33mD create_tensor: loading tensor blk.35.attn_output.weight
[0m[34m0.01.087.923[0m [33mD create_tensor: loading tensor blk.35.attn_q_norm.weight
[0m[34m0.01.087.926[0m [33mD create_tensor: loading tensor blk.35.attn_k_norm.weight
[0m[34m0.01.087.928[0m [33mD create_tensor: loading tensor blk.35.ffn_gate.weight
[0m[34m0.01.087.931[0m [33mD create_tensor: loading tensor blk.35.ffn_down.weight
[0m[34m0.01.087.933[0m [33mD create_tensor: loading tensor blk.35.ffn_up.weight
[0m[34m0.01.087.936[0m [33mD create_tensor: loading tensor blk.36.attn_norm.weight
[0m[34m0.01.087.938[0m [33mD create_tensor: loading tensor blk.36.post_attention_norm.weight
[0m[34m0.01.087.941[0m [33mD create_tensor: loading tensor blk.36.attn_qkv.weight
[0m[34m0.01.087.944[0m [33mD create_tensor: loading tensor blk.36.attn_gate.weight
[0m[34m0.01.087.946[0m [33mD create_tensor: loading tensor blk.36.ssm_conv1d.weight
[0m[34m0.01.087.949[0m [33mD create_tensor: loading tensor blk.36.ssm_dt.bias
[0m[34m0.01.087.951[0m [33mD create_tensor: loading tensor blk.36.ssm_a
[0m[34m0.01.087.954[0m [33mD create_tensor: loading tensor blk.36.ssm_beta.weight
[0m[34m0.01.087.956[0m [33mD create_tensor: loading tensor blk.36.ssm_alpha.weight
[0m[34m0.01.087.959[0m [33mD create_tensor: loading tensor blk.36.ssm_norm.weight
[0m[34m0.01.087.961[0m [33mD create_tensor: loading tensor blk.36.ssm_out.weight
[0m[34m0.01.087.964[0m [33mD create_tensor: loading tensor blk.36.ffn_gate.weight
[0m[34m0.01.087.966[0m [33mD create_tensor: loading tensor blk.36.ffn_down.weight
[0m[34m0.01.087.969[0m [33mD create_tensor: loading tensor blk.36.ffn_up.weight
[0m[34m0.01.087.971[0m [33mD create_tensor: loading tensor blk.37.attn_norm.weight
[0m[34m0.01.087.974[0m [33mD create_tensor: loading tensor blk.37.post_attention_norm.weight
[0m[34m0.01.087.977[0m [33mD create_tensor: loading tensor blk.37.attn_qkv.weight
[0m[34m0.01.087.979[0m [33mD create_tensor: loading tensor blk.37.attn_gate.weight
[0m[34m0.01.087.982[0m [33mD create_tensor: loading tensor blk.37.ssm_conv1d.weight
[0m[34m0.01.087.985[0m [33mD create_tensor: loading tensor blk.37.ssm_dt.bias
[0m[34m0.01.087.987[0m [33mD create_tensor: loading tensor blk.37.ssm_a
[0m[34m0.01.087.990[0m [33mD create_tensor: loading tensor blk.37.ssm_beta.weight
[0m[34m0.01.087.992[0m [33mD create_tensor: loading tensor blk.37.ssm_alpha.weight
[0m[34m0.01.087.995[0m [33mD create_tensor: loading tensor blk.37.ssm_norm.weight
[0m[34m0.01.087.997[0m [33mD create_tensor: loading tensor blk.37.ssm_out.weight
[0m[34m0.01.088.000[0m [33mD create_tensor: loading tensor blk.37.ffn_gate.weight
[0m[34m0.01.088.002[0m [33mD create_tensor: loading tensor blk.37.ffn_down.weight
[0m[34m0.01.088.005[0m [33mD create_tensor: loading tensor blk.37.ffn_up.weight
[0m[34m0.01.088.008[0m [33mD create_tensor: loading tensor blk.38.attn_norm.weight
[0m[34m0.01.088.011[0m [33mD create_tensor: loading tensor blk.38.post_attention_norm.weight
[0m[34m0.01.088.014[0m [33mD create_tensor: loading tensor blk.38.attn_qkv.weight
[0m[34m0.01.088.016[0m [33mD create_tensor: loading tensor blk.38.attn_gate.weight
[0m[34m0.01.088.019[0m [33mD create_tensor: loading tensor blk.38.ssm_conv1d.weight
[0m[34m0.01.088.022[0m [33mD create_tensor: loading tensor blk.38.ssm_dt.bias
[0m[34m0.01.088.024[0m [33mD create_tensor: loading tensor blk.38.ssm_a
[0m[34m0.01.088.027[0m [33mD create_tensor: loading tensor blk.38.ssm_beta.weight
[0m[34m0.01.088.030[0m [33mD create_tensor: loading tensor blk.38.ssm_alpha.weight
[0m[34m0.01.088.032[0m [33mD create_tensor: loading tensor blk.38.ssm_norm.weight
[0m[34m0.01.088.035[0m [33mD create_tensor: loading tensor blk.38.ssm_out.weight
[0m[34m0.01.088.038[0m [33mD create_tensor: loading tensor blk.38.ffn_gate.weight
[0m[34m0.01.088.040[0m [33mD create_tensor: loading tensor blk.38.ffn_down.weight
[0m[34m0.01.088.043[0m [33mD create_tensor: loading tensor blk.38.ffn_up.weight
[0m[34m0.01.088.045[0m [33mD create_tensor: loading tensor blk.39.attn_norm.weight
[0m[34m0.01.088.048[0m [33mD create_tensor: loading tensor blk.39.post_attention_norm.weight
[0m[34m0.01.088.052[0m [33mD create_tensor: loading tensor blk.39.attn_q.weight
[0m[34m0.01.088.055[0m [33mD create_tensor: loading tensor blk.39.attn_k.weight
[0m[34m0.01.088.057[0m [33mD create_tensor: loading tensor blk.39.attn_v.weight
[0m[34m0.01.088.063[0m [33mD create_tensor: loading tensor blk.39.attn_output.weight
[0m[34m0.01.088.066[0m [33mD create_tensor: loading tensor blk.39.attn_q_norm.weight
[0m[34m0.01.088.069[0m [33mD create_tensor: loading tensor blk.39.attn_k_norm.weight
[0m[34m0.01.088.072[0m [33mD create_tensor: loading tensor blk.39.ffn_gate.weight
[0m[34m0.01.088.074[0m [33mD create_tensor: loading tensor blk.39.ffn_down.weight
[0m[34m0.01.088.077[0m [33mD create_tensor: loading tensor blk.39.ffn_up.weight
[0m[34m0.01.088.079[0m [33mD create_tensor: loading tensor blk.40.attn_norm.weight
[0m[34m0.01.088.082[0m [33mD create_tensor: loading tensor blk.40.post_attention_norm.weight
[0m[34m0.01.088.085[0m [33mD create_tensor: loading tensor blk.40.attn_qkv.weight
[0m[34m0.01.088.088[0m [33mD create_tensor: loading tensor blk.40.attn_gate.weight
[0m[34m0.01.088.090[0m [33mD create_tensor: loading tensor blk.40.ssm_conv1d.weight
[0m[34m0.01.088.093[0m [33mD create_tensor: loading tensor blk.40.ssm_dt.bias
[0m[34m0.01.088.096[0m [33mD create_tensor: loading tensor blk.40.ssm_a
[0m[34m0.01.088.099[0m [33mD create_tensor: loading tensor blk.40.ssm_beta.weight
[0m[34m0.01.088.101[0m [33mD create_tensor: loading tensor blk.40.ssm_alpha.weight
[0m[34m0.01.088.104[0m [33mD create_tensor: loading tensor blk.40.ssm_norm.weight
[0m[34m0.01.088.107[0m [33mD create_tensor: loading tensor blk.40.ssm_out.weight
[0m[34m0.01.088.109[0m [33mD create_tensor: loading tensor blk.40.ffn_gate.weight
[0m[34m0.01.088.112[0m [33mD create_tensor: loading tensor blk.40.ffn_down.weight
[0m[34m0.01.088.114[0m [33mD create_tensor: loading tensor blk.40.ffn_up.weight
[0m[34m0.01.088.117[0m [33mD create_tensor: loading tensor blk.41.attn_norm.weight
[0m[34m0.01.088.120[0m [33mD create_tensor: loading tensor blk.41.post_attention_norm.weight
[0m[34m0.01.088.123[0m [33mD create_tensor: loading tensor blk.41.attn_qkv.weight
[0m[34m0.01.088.125[0m [33mD create_tensor: loading tensor blk.41.attn_gate.weight
[0m[34m0.01.088.128[0m [33mD create_tensor: loading tensor blk.41.ssm_conv1d.weight
[0m[34m0.01.088.131[0m [33mD create_tensor: loading tensor blk.41.ssm_dt.bias
[0m[34m0.01.088.133[0m [33mD create_tensor: loading tensor blk.41.ssm_a
[0m[34m0.01.088.136[0m [33mD create_tensor: loading tensor blk.41.ssm_beta.weight
[0m[34m0.01.088.139[0m [33mD create_tensor: loading tensor blk.41.ssm_alpha.weight
[0m[34m0.01.088.141[0m [33mD create_tensor: loading tensor blk.41.ssm_norm.weight
[0m[34m0.01.088.144[0m [33mD create_tensor: loading tensor blk.41.ssm_out.weight
[0m[34m0.01.088.147[0m [33mD create_tensor: loading tensor blk.41.ffn_gate.weight
[0m[34m0.01.088.149[0m [33mD create_tensor: loading tensor blk.41.ffn_down.weight
[0m[34m0.01.088.152[0m [33mD create_tensor: loading tensor blk.41.ffn_up.weight
[0m[34m0.01.088.155[0m [33mD create_tensor: loading tensor blk.42.attn_norm.weight
[0m[34m0.01.088.157[0m [33mD create_tensor: loading tensor blk.42.post_attention_norm.weight
[0m[34m0.01.088.160[0m [33mD create_tensor: loading tensor blk.42.attn_qkv.weight
[0m[34m0.01.088.163[0m [33mD create_tensor: loading tensor blk.42.attn_gate.weight
[0m[34m0.01.088.166[0m [33mD create_tensor: loading tensor blk.42.ssm_conv1d.weight
[0m[34m0.01.088.168[0m [33mD create_tensor: loading tensor blk.42.ssm_dt.bias
[0m[34m0.01.088.171[0m [33mD create_tensor: loading tensor blk.42.ssm_a
[0m[34m0.01.088.174[0m [33mD create_tensor: loading tensor blk.42.ssm_beta.weight
[0m[34m0.01.088.176[0m [33mD create_tensor: loading tensor blk.42.ssm_alpha.weight
[0m[34m0.01.088.179[0m [33mD create_tensor: loading tensor blk.42.ssm_norm.weight
[0m[34m0.01.088.182[0m [33mD create_tensor: loading tensor blk.42.ssm_out.weight
[0m[34m0.01.088.184[0m [33mD create_tensor: loading tensor blk.42.ffn_gate.weight
[0m[34m0.01.088.187[0m [33mD create_tensor: loading tensor blk.42.ffn_down.weight
[0m[34m0.01.088.190[0m [33mD create_tensor: loading tensor blk.42.ffn_up.weight
[0m[34m0.01.088.193[0m [33mD create_tensor: loading tensor blk.43.attn_norm.weight
[0m[34m0.01.088.195[0m [33mD create_tensor: loading tensor blk.43.post_attention_norm.weight
[0m[34m0.01.088.199[0m [33mD create_tensor: loading tensor blk.43.attn_q.weight
[0m[34m0.01.088.202[0m [33mD create_tensor: loading tensor blk.43.attn_k.weight
[0m[34m0.01.088.205[0m [33mD create_tensor: loading tensor blk.43.attn_v.weight
[0m[34m0.01.088.210[0m [33mD create_tensor: loading tensor blk.43.attn_output.weight
[0m[34m0.01.088.213[0m [33mD create_tensor: loading tensor blk.43.attn_q_norm.weight
[0m[34m0.01.088.216[0m [33mD create_tensor: loading tensor blk.43.attn_k_norm.weight
[0m[34m0.01.088.218[0m [33mD create_tensor: loading tensor blk.43.ffn_gate.weight
[0m[34m0.01.088.221[0m [33mD create_tensor: loading tensor blk.43.ffn_down.weight
[0m[34m0.01.088.225[0m [33mD create_tensor: loading tensor blk.43.ffn_up.weight
[0m[34m0.01.088.228[0m [33mD create_tensor: loading tensor blk.44.attn_norm.weight
[0m[34m0.01.088.230[0m [33mD create_tensor: loading tensor blk.44.post_attention_norm.weight
[0m[34m0.01.088.233[0m [33mD create_tensor: loading tensor blk.44.attn_qkv.weight
[0m[34m0.01.088.236[0m [33mD create_tensor: loading tensor blk.44.attn_gate.weight
[0m[34m0.01.088.239[0m [33mD create_tensor: loading tensor blk.44.ssm_conv1d.weight
[0m[34m0.01.088.242[0m [33mD create_tensor: loading tensor blk.44.ssm_dt.bias
[0m[34m0.01.088.244[0m [33mD create_tensor: loading tensor blk.44.ssm_a
[0m[34m0.01.088.247[0m [33mD create_tensor: loading tensor blk.44.ssm_beta.weight
[0m[34m0.01.088.250[0m [33mD create_tensor: loading tensor blk.44.ssm_alpha.weight
[0m[34m0.01.088.252[0m [33mD create_tensor: loading tensor blk.44.ssm_norm.weight
[0m[34m0.01.088.256[0m [33mD create_tensor: loading tensor blk.44.ssm_out.weight
[0m[34m0.01.088.259[0m [33mD create_tensor: loading tensor blk.44.ffn_gate.weight
[0m[34m0.01.088.261[0m [33mD create_tensor: loading tensor blk.44.ffn_down.weight
[0m[34m0.01.088.264[0m [33mD create_tensor: loading tensor blk.44.ffn_up.weight
[0m[34m0.01.088.267[0m [33mD create_tensor: loading tensor blk.45.attn_norm.weight
[0m[34m0.01.088.270[0m [33mD create_tensor: loading tensor blk.45.post_attention_norm.weight
[0m[34m0.01.088.272[0m [33mD create_tensor: loading tensor blk.45.attn_qkv.weight
[0m[34m0.01.088.275[0m [33mD create_tensor: loading tensor blk.45.attn_gate.weight
[0m[34m0.01.088.278[0m [33mD create_tensor: loading tensor blk.45.ssm_conv1d.weight
[0m[34m0.01.088.281[0m [33mD create_tensor: loading tensor blk.45.ssm_dt.bias
[0m[34m0.01.088.283[0m [33mD create_tensor: loading tensor blk.45.ssm_a
[0m[34m0.01.088.287[0m [33mD create_tensor: loading tensor blk.45.ssm_beta.weight
[0m[34m0.01.088.290[0m [33mD create_tensor: loading tensor blk.45.ssm_alpha.weight
[0m[34m0.01.088.293[0m [33mD create_tensor: loading tensor blk.45.ssm_norm.weight
[0m[34m0.01.088.295[0m [33mD create_tensor: loading tensor blk.45.ssm_out.weight
[0m[34m0.01.088.298[0m [33mD create_tensor: loading tensor blk.45.ffn_gate.weight
[0m[34m0.01.088.300[0m [33mD create_tensor: loading tensor blk.45.ffn_down.weight
[0m[34m0.01.088.303[0m [33mD create_tensor: loading tensor blk.45.ffn_up.weight
[0m[34m0.01.088.306[0m [33mD create_tensor: loading tensor blk.46.attn_norm.weight
[0m[34m0.01.088.308[0m [33mD create_tensor: loading tensor blk.46.post_attention_norm.weight
[0m[34m0.01.088.311[0m [33mD create_tensor: loading tensor blk.46.attn_qkv.weight
[0m[34m0.01.088.314[0m [33mD create_tensor: loading tensor blk.46.attn_gate.weight
[0m[34m0.01.088.318[0m [33mD create_tensor: loading tensor blk.46.ssm_conv1d.weight
[0m[34m0.01.088.321[0m [33mD create_tensor: loading tensor blk.46.ssm_dt.bias
[0m[34m0.01.088.324[0m [33mD create_tensor: loading tensor blk.46.ssm_a
[0m[34m0.01.088.326[0m [33mD create_tensor: loading tensor blk.46.ssm_beta.weight
[0m[34m0.01.088.329[0m [33mD create_tensor: loading tensor blk.46.ssm_alpha.weight
[0m[34m0.01.088.332[0m [33mD create_tensor: loading tensor blk.46.ssm_norm.weight
[0m[34m0.01.088.334[0m [33mD create_tensor: loading tensor blk.46.ssm_out.weight
[0m[34m0.01.088.337[0m [33mD create_tensor: loading tensor blk.46.ffn_gate.weight
[0m[34m0.01.088.339[0m [33mD create_tensor: loading tensor blk.46.ffn_down.weight
[0m[34m0.01.088.342[0m [33mD create_tensor: loading tensor blk.46.ffn_up.weight
[0m[34m0.01.088.345[0m [33mD create_tensor: loading tensor blk.47.attn_norm.weight
[0m[34m0.01.088.348[0m [33mD create_tensor: loading tensor blk.47.post_attention_norm.weight
[0m[34m0.01.088.353[0m [33mD create_tensor: loading tensor blk.47.attn_q.weight
[0m[34m0.01.088.355[0m [33mD create_tensor: loading tensor blk.47.attn_k.weight
[0m[34m0.01.088.358[0m [33mD create_tensor: loading tensor blk.47.attn_v.weight
[0m[34m0.01.088.364[0m [33mD create_tensor: loading tensor blk.47.attn_output.weight
[0m[34m0.01.088.367[0m [33mD create_tensor: loading tensor blk.47.attn_q_norm.weight
[0m[34m0.01.088.369[0m [33mD create_tensor: loading tensor blk.47.attn_k_norm.weight
[0m[34m0.01.088.372[0m [33mD create_tensor: loading tensor blk.47.ffn_gate.weight
[0m[34m0.01.088.374[0m [33mD create_tensor: loading tensor blk.47.ffn_down.weight
[0m[34m0.01.088.377[0m [33mD create_tensor: loading tensor blk.47.ffn_up.weight
[0m[34m0.01.088.380[0m [33mD create_tensor: loading tensor blk.48.attn_norm.weight
[0m[34m0.01.088.383[0m [33mD create_tensor: loading tensor blk.48.post_attention_norm.weight
[0m[34m0.01.088.387[0m [33mD create_tensor: loading tensor blk.48.attn_qkv.weight
[0m[34m0.01.088.390[0m [33mD create_tensor: loading tensor blk.48.attn_gate.weight
[0m[34m0.01.088.392[0m [33mD create_tensor: loading tensor blk.48.ssm_conv1d.weight
[0m[34m0.01.088.395[0m [33mD create_tensor: loading tensor blk.48.ssm_dt.bias
[0m[34m0.01.088.398[0m [33mD create_tensor: loading tensor blk.48.ssm_a
[0m[34m0.01.088.400[0m [33mD create_tensor: loading tensor blk.48.ssm_beta.weight
[0m[34m0.01.088.403[0m [33mD create_tensor: loading tensor blk.48.ssm_alpha.weight
[0m[34m0.01.088.406[0m [33mD create_tensor: loading tensor blk.48.ssm_norm.weight
[0m[34m0.01.088.409[0m [33mD create_tensor: loading tensor blk.48.ssm_out.weight
[0m[34m0.01.088.411[0m [33mD create_tensor: loading tensor blk.48.ffn_gate.weight
[0m[34m0.01.088.414[0m [33mD create_tensor: loading tensor blk.48.ffn_down.weight
[0m[34m0.01.088.418[0m [33mD create_tensor: loading tensor blk.48.ffn_up.weight
[0m[34m0.01.088.420[0m [33mD create_tensor: loading tensor blk.49.attn_norm.weight
[0m[34m0.01.088.423[0m [33mD create_tensor: loading tensor blk.49.post_attention_norm.weight
[0m[34m0.01.088.426[0m [33mD create_tensor: loading tensor blk.49.attn_qkv.weight
[0m[34m0.01.088.429[0m [33mD create_tensor: loading tensor blk.49.attn_gate.weight
[0m[34m0.01.088.431[0m [33mD create_tensor: loading tensor blk.49.ssm_conv1d.weight
[0m[34m0.01.088.434[0m [33mD create_tensor: loading tensor blk.49.ssm_dt.bias
[0m[34m0.01.088.437[0m [33mD create_tensor: loading tensor blk.49.ssm_a
[0m[34m0.01.088.456[0m [33mD create_tensor: loading tensor blk.49.ssm_beta.weight
[0m[34m0.01.088.458[0m [33mD create_tensor: loading tensor blk.49.ssm_alpha.weight
[0m[34m0.01.088.461[0m [33mD create_tensor: loading tensor blk.49.ssm_norm.weight
[0m[34m0.01.088.465[0m [33mD create_tensor: loading tensor blk.49.ssm_out.weight
[0m[34m0.01.088.468[0m [33mD create_tensor: loading tensor blk.49.ffn_gate.weight
[0m[34m0.01.088.470[0m [33mD create_tensor: loading tensor blk.49.ffn_down.weight
[0m[34m0.01.088.473[0m [33mD create_tensor: loading tensor blk.49.ffn_up.weight
[0m[34m0.01.088.476[0m [33mD create_tensor: loading tensor blk.50.attn_norm.weight
[0m[34m0.01.088.479[0m [33mD create_tensor: loading tensor blk.50.post_attention_norm.weight
[0m[34m0.01.088.481[0m [33mD create_tensor: loading tensor blk.50.attn_qkv.weight
[0m[34m0.01.088.484[0m [33mD create_tensor: loading tensor blk.50.attn_gate.weight
[0m[34m0.01.088.487[0m [33mD create_tensor: loading tensor blk.50.ssm_conv1d.weight
[0m[34m0.01.088.490[0m [33mD create_tensor: loading tensor blk.50.ssm_dt.bias
[0m[34m0.01.088.492[0m [33mD create_tensor: loading tensor blk.50.ssm_a
[0m[34m0.01.088.496[0m [33mD create_tensor: loading tensor blk.50.ssm_beta.weight
[0m[34m0.01.088.499[0m [33mD create_tensor: loading tensor blk.50.ssm_alpha.weight
[0m[34m0.01.088.502[0m [33mD create_tensor: loading tensor blk.50.ssm_norm.weight
[0m[34m0.01.088.504[0m [33mD create_tensor: loading tensor blk.50.ssm_out.weight
[0m[34m0.01.088.507[0m [33mD create_tensor: loading tensor blk.50.ffn_gate.weight
[0m[34m0.01.088.510[0m [33mD create_tensor: loading tensor blk.50.ffn_down.weight
[0m[34m0.01.088.512[0m [33mD create_tensor: loading tensor blk.50.ffn_up.weight
[0m[34m0.01.088.515[0m [33mD create_tensor: loading tensor blk.51.attn_norm.weight
[0m[34m0.01.088.518[0m [33mD create_tensor: loading tensor blk.51.post_attention_norm.weight
[0m[34m0.01.088.522[0m [33mD create_tensor: loading tensor blk.51.attn_q.weight
[0m[34m0.01.088.525[0m [33mD create_tensor: loading tensor blk.51.attn_k.weight
[0m[34m0.01.088.528[0m [33mD create_tensor: loading tensor blk.51.attn_v.weight
[0m[34m0.01.088.534[0m [33mD create_tensor: loading tensor blk.51.attn_output.weight
[0m[34m0.01.088.537[0m [33mD create_tensor: loading tensor blk.51.attn_q_norm.weight
[0m[34m0.01.088.540[0m [33mD create_tensor: loading tensor blk.51.attn_k_norm.weight
[0m[34m0.01.088.545[0m [33mD create_tensor: loading tensor blk.51.ffn_gate.weight
[0m[34m0.01.088.548[0m [33mD create_tensor: loading tensor blk.51.ffn_down.weight
[0m[34m0.01.088.550[0m [33mD create_tensor: loading tensor blk.51.ffn_up.weight
[0m[34m0.01.088.553[0m [33mD create_tensor: loading tensor blk.52.attn_norm.weight
[0m[34m0.01.088.556[0m [33mD create_tensor: loading tensor blk.52.post_attention_norm.weight
[0m[34m0.01.088.559[0m [33mD create_tensor: loading tensor blk.52.attn_qkv.weight
[0m[34m0.01.088.561[0m [33mD create_tensor: loading tensor blk.52.attn_gate.weight
[0m[34m0.01.088.565[0m [33mD create_tensor: loading tensor blk.52.ssm_conv1d.weight
[0m[34m0.01.088.568[0m [33mD create_tensor: loading tensor blk.52.ssm_dt.bias
[0m[34m0.01.088.571[0m [33mD create_tensor: loading tensor blk.52.ssm_a
[0m[34m0.01.088.573[0m [33mD create_tensor: loading tensor blk.52.ssm_beta.weight
[0m[34m0.01.088.576[0m [33mD create_tensor: loading tensor blk.52.ssm_alpha.weight
[0m[34m0.01.088.580[0m [33mD create_tensor: loading tensor blk.52.ssm_norm.weight
[0m[34m0.01.088.582[0m [33mD create_tensor: loading tensor blk.52.ssm_out.weight
[0m[34m0.01.088.585[0m [33mD create_tensor: loading tensor blk.52.ffn_gate.weight
[0m[34m0.01.088.588[0m [33mD create_tensor: loading tensor blk.52.ffn_down.weight
[0m[34m0.01.088.590[0m [33mD create_tensor: loading tensor blk.52.ffn_up.weight
[0m[34m0.01.088.593[0m [33mD create_tensor: loading tensor blk.53.attn_norm.weight
[0m[34m0.01.088.597[0m [33mD create_tensor: loading tensor blk.53.post_attention_norm.weight
[0m[34m0.01.088.600[0m [33mD create_tensor: loading tensor blk.53.attn_qkv.weight
[0m[34m0.01.088.603[0m [33mD create_tensor: loading tensor blk.53.attn_gate.weight
[0m[34m0.01.088.606[0m [33mD create_tensor: loading tensor blk.53.ssm_conv1d.weight
[0m[34m0.01.088.609[0m [33mD create_tensor: loading tensor blk.53.ssm_dt.bias
[0m[34m0.01.088.611[0m [33mD create_tensor: loading tensor blk.53.ssm_a
[0m[34m0.01.088.614[0m [33mD create_tensor: loading tensor blk.53.ssm_beta.weight
[0m[34m0.01.088.617[0m [33mD create_tensor: loading tensor blk.53.ssm_alpha.weight
[0m[34m0.01.088.620[0m [33mD create_tensor: loading tensor blk.53.ssm_norm.weight
[0m[34m0.01.088.622[0m [33mD create_tensor: loading tensor blk.53.ssm_out.weight
[0m[34m0.01.088.625[0m [33mD create_tensor: loading tensor blk.53.ffn_gate.weight
[0m[34m0.01.088.628[0m [33mD create_tensor: loading tensor blk.53.ffn_down.weight
[0m[34m0.01.088.632[0m [33mD create_tensor: loading tensor blk.53.ffn_up.weight
[0m[34m0.01.088.635[0m [33mD create_tensor: loading tensor blk.54.attn_norm.weight
[0m[34m0.01.088.637[0m [33mD create_tensor: loading tensor blk.54.post_attention_norm.weight
[0m[34m0.01.088.640[0m [33mD create_tensor: loading tensor blk.54.attn_qkv.weight
[0m[34m0.01.088.643[0m [33mD create_tensor: loading tensor blk.54.attn_gate.weight
[0m[34m0.01.088.646[0m [33mD create_tensor: loading tensor blk.54.ssm_conv1d.weight
[0m[34m0.01.088.649[0m [33mD create_tensor: loading tensor blk.54.ssm_dt.bias
[0m[34m0.01.088.652[0m [33mD create_tensor: loading tensor blk.54.ssm_a
[0m[34m0.01.088.654[0m [33mD create_tensor: loading tensor blk.54.ssm_beta.weight
[0m[34m0.01.088.657[0m [33mD create_tensor: loading tensor blk.54.ssm_alpha.weight
[0m[34m0.01.088.660[0m [33mD create_tensor: loading tensor blk.54.ssm_norm.weight
[0m[34m0.01.088.664[0m [33mD create_tensor: loading tensor blk.54.ssm_out.weight
[0m[34m0.01.088.666[0m [33mD create_tensor: loading tensor blk.54.ffn_gate.weight
[0m[34m0.01.088.669[0m [33mD create_tensor: loading tensor blk.54.ffn_down.weight
[0m[34m0.01.088.672[0m [33mD create_tensor: loading tensor blk.54.ffn_up.weight
[0m[34m0.01.088.675[0m [33mD create_tensor: loading tensor blk.55.attn_norm.weight
[0m[34m0.01.088.678[0m [33mD create_tensor: loading tensor blk.55.post_attention_norm.weight
[0m[34m0.01.088.682[0m [33mD create_tensor: loading tensor blk.55.attn_q.weight
[0m[34m0.01.088.685[0m [33mD create_tensor: loading tensor blk.55.attn_k.weight
[0m[34m0.01.088.688[0m [33mD create_tensor: loading tensor blk.55.attn_v.weight
[0m[34m0.01.088.694[0m [33mD create_tensor: loading tensor blk.55.attn_output.weight
[0m[34m0.01.088.697[0m [33mD create_tensor: loading tensor blk.55.attn_q_norm.weight
[0m[34m0.01.088.701[0m [33mD create_tensor: loading tensor blk.55.attn_k_norm.weight
[0m[34m0.01.088.704[0m [33mD create_tensor: loading tensor blk.55.ffn_gate.weight
[0m[34m0.01.088.706[0m [33mD create_tensor: loading tensor blk.55.ffn_down.weight
[0m[34m0.01.088.709[0m [33mD create_tensor: loading tensor blk.55.ffn_up.weight
[0m[34m0.01.088.712[0m [33mD create_tensor: loading tensor blk.56.attn_norm.weight
[0m[34m0.01.088.715[0m [33mD create_tensor: loading tensor blk.56.post_attention_norm.weight
[0m[34m0.01.088.718[0m [33mD create_tensor: loading tensor blk.56.attn_qkv.weight
[0m[34m0.01.088.721[0m [33mD create_tensor: loading tensor blk.56.attn_gate.weight
[0m[34m0.01.088.723[0m [33mD create_tensor: loading tensor blk.56.ssm_conv1d.weight
[0m[34m0.01.088.726[0m [33mD create_tensor: loading tensor blk.56.ssm_dt.bias
[0m[34m0.01.088.729[0m [33mD create_tensor: loading tensor blk.56.ssm_a
[0m[34m0.01.088.733[0m [33mD create_tensor: loading tensor blk.56.ssm_beta.weight
[0m[34m0.01.088.736[0m [33mD create_tensor: loading tensor blk.56.ssm_alpha.weight
[0m[34m0.01.088.739[0m [33mD create_tensor: loading tensor blk.56.ssm_norm.weight
[0m[34m0.01.088.741[0m [33mD create_tensor: loading tensor blk.56.ssm_out.weight
[0m[34m0.01.088.744[0m [33mD create_tensor: loading tensor blk.56.ffn_gate.weight
[0m[34m0.01.088.747[0m [33mD create_tensor: loading tensor blk.56.ffn_down.weight
[0m[34m0.01.088.750[0m [33mD create_tensor: loading tensor blk.56.ffn_up.weight
[0m[34m0.01.088.752[0m [33mD create_tensor: loading tensor blk.57.attn_norm.weight
[0m[34m0.01.088.755[0m [33mD create_tensor: loading tensor blk.57.post_attention_norm.weight
[0m[34m0.01.088.758[0m [33mD create_tensor: loading tensor blk.57.attn_qkv.weight
[0m[34m0.01.088.761[0m [33mD create_tensor: loading tensor blk.57.attn_gate.weight
[0m[34m0.01.088.765[0m [33mD create_tensor: loading tensor blk.57.ssm_conv1d.weight
[0m[34m0.01.088.768[0m [33mD create_tensor: loading tensor blk.57.ssm_dt.bias
[0m[34m0.01.088.770[0m [33mD create_tensor: loading tensor blk.57.ssm_a
[0m[34m0.01.088.773[0m [33mD create_tensor: loading tensor blk.57.ssm_beta.weight
[0m[34m0.01.088.776[0m [33mD create_tensor: loading tensor blk.57.ssm_alpha.weight
[0m[34m0.01.088.779[0m [33mD create_tensor: loading tensor blk.57.ssm_norm.weight
[0m[34m0.01.088.782[0m [33mD create_tensor: loading tensor blk.57.ssm_out.weight
[0m[34m0.01.088.784[0m [33mD create_tensor: loading tensor blk.57.ffn_gate.weight
[0m[34m0.01.088.787[0m [33mD create_tensor: loading tensor blk.57.ffn_down.weight
[0m[34m0.01.088.790[0m [33mD create_tensor: loading tensor blk.57.ffn_up.weight
[0m[34m0.01.088.793[0m [33mD create_tensor: loading tensor blk.58.attn_norm.weight
[0m[34m0.01.088.800[0m [33mD create_tensor: loading tensor blk.58.post_attention_norm.weight
[0m[34m0.01.088.802[0m [33mD create_tensor: loading tensor blk.58.attn_qkv.weight
[0m[34m0.01.088.805[0m [33mD create_tensor: loading tensor blk.58.attn_gate.weight
[0m[34m0.01.088.808[0m [33mD create_tensor: loading tensor blk.58.ssm_conv1d.weight
[0m[34m0.01.088.811[0m [33mD create_tensor: loading tensor blk.58.ssm_dt.bias
[0m[34m0.01.088.814[0m [33mD create_tensor: loading tensor blk.58.ssm_a
[0m[34m0.01.088.817[0m [33mD create_tensor: loading tensor blk.58.ssm_beta.weight
[0m[34m0.01.088.820[0m [33mD create_tensor: loading tensor blk.58.ssm_alpha.weight
[0m[34m0.01.088.823[0m [33mD create_tensor: loading tensor blk.58.ssm_norm.weight
[0m[34m0.01.088.825[0m [33mD create_tensor: loading tensor blk.58.ssm_out.weight
[0m[34m0.01.088.828[0m [33mD create_tensor: loading tensor blk.58.ffn_gate.weight
[0m[34m0.01.088.832[0m [33mD create_tensor: loading tensor blk.58.ffn_down.weight
[0m[34m0.01.088.834[0m [33mD create_tensor: loading tensor blk.58.ffn_up.weight
[0m[34m0.01.088.837[0m [33mD create_tensor: loading tensor blk.59.attn_norm.weight
[0m[34m0.01.088.840[0m [33mD create_tensor: loading tensor blk.59.post_attention_norm.weight
[0m[34m0.01.088.844[0m [33mD create_tensor: loading tensor blk.59.attn_q.weight
[0m[34m0.01.088.847[0m [33mD create_tensor: loading tensor blk.59.attn_k.weight
[0m[34m0.01.088.850[0m [33mD create_tensor: loading tensor blk.59.attn_v.weight
[0m[34m0.01.088.856[0m [33mD create_tensor: loading tensor blk.59.attn_output.weight
[0m[34m0.01.088.859[0m [33mD create_tensor: loading tensor blk.59.attn_q_norm.weight
[0m[34m0.01.088.862[0m [33mD create_tensor: loading tensor blk.59.attn_k_norm.weight
[0m[34m0.01.088.865[0m [33mD create_tensor: loading tensor blk.59.ffn_gate.weight
[0m[34m0.01.088.868[0m [33mD create_tensor: loading tensor blk.59.ffn_down.weight
[0m[34m0.01.088.871[0m [33mD create_tensor: loading tensor blk.59.ffn_up.weight
[0m[34m0.01.088.874[0m [33mD create_tensor: loading tensor blk.60.attn_norm.weight
[0m[34m0.01.088.877[0m [33mD create_tensor: loading tensor blk.60.post_attention_norm.weight
[0m[34m0.01.088.880[0m [33mD create_tensor: loading tensor blk.60.attn_qkv.weight
[0m[34m0.01.088.883[0m [33mD create_tensor: loading tensor blk.60.attn_gate.weight
[0m[34m0.01.088.886[0m [33mD create_tensor: loading tensor blk.60.ssm_conv1d.weight
[0m[34m0.01.088.888[0m [33mD create_tensor: loading tensor blk.60.ssm_dt.bias
[0m[34m0.01.088.891[0m [33mD create_tensor: loading tensor blk.60.ssm_a
[0m[34m0.01.088.894[0m [33mD create_tensor: loading tensor blk.60.ssm_beta.weight
[0m[34m0.01.088.897[0m [33mD create_tensor: loading tensor blk.60.ssm_alpha.weight
[0m[34m0.01.088.900[0m [33mD create_tensor: loading tensor blk.60.ssm_norm.weight
[0m[34m0.01.088.903[0m [33mD create_tensor: loading tensor blk.60.ssm_out.weight
[0m[34m0.01.088.906[0m [33mD create_tensor: loading tensor blk.60.ffn_gate.weight
[0m[34m0.01.088.909[0m [33mD create_tensor: loading tensor blk.60.ffn_down.weight
[0m[34m0.01.088.911[0m [33mD create_tensor: loading tensor blk.60.ffn_up.weight
[0m[34m0.01.088.914[0m [33mD create_tensor: loading tensor blk.61.attn_norm.weight
[0m[34m0.01.088.917[0m [33mD create_tensor: loading tensor blk.61.post_attention_norm.weight
[0m[34m0.01.088.920[0m [33mD create_tensor: loading tensor blk.61.attn_qkv.weight
[0m[34m0.01.088.923[0m [33mD create_tensor: loading tensor blk.61.attn_gate.weight
[0m[34m0.01.088.926[0m [33mD create_tensor: loading tensor blk.61.ssm_conv1d.weight
[0m[34m0.01.088.929[0m [33mD create_tensor: loading tensor blk.61.ssm_dt.bias
[0m[34m0.01.088.932[0m [33mD create_tensor: loading tensor blk.61.ssm_a
[0m[34m0.01.088.936[0m [33mD create_tensor: loading tensor blk.61.ssm_beta.weight
[0m[34m0.01.088.939[0m [33mD create_tensor: loading tensor blk.61.ssm_alpha.weight
[0m[34m0.01.088.942[0m [33mD create_tensor: loading tensor blk.61.ssm_norm.weight
[0m[34m0.01.088.945[0m [33mD create_tensor: loading tensor blk.61.ssm_out.weight
[0m[34m0.01.088.948[0m [33mD create_tensor: loading tensor blk.61.ffn_gate.weight
[0m[34m0.01.088.951[0m [33mD create_tensor: loading tensor blk.61.ffn_down.weight
[0m[34m0.01.088.953[0m [33mD create_tensor: loading tensor blk.61.ffn_up.weight
[0m[34m0.01.088.956[0m [33mD create_tensor: loading tensor blk.62.attn_norm.weight
[0m[34m0.01.088.960[0m [33mD create_tensor: loading tensor blk.62.post_attention_norm.weight
[0m[34m0.01.088.963[0m [33mD create_tensor: loading tensor blk.62.attn_qkv.weight
[0m[34m0.01.088.966[0m [33mD create_tensor: loading tensor blk.62.attn_gate.weight
[0m[34m0.01.088.970[0m [33mD create_tensor: loading tensor blk.62.ssm_conv1d.weight
[0m[34m0.01.088.973[0m [33mD create_tensor: loading tensor blk.62.ssm_dt.bias
[0m[34m0.01.088.975[0m [33mD create_tensor: loading tensor blk.62.ssm_a
[0m[34m0.01.088.978[0m [33mD create_tensor: loading tensor blk.62.ssm_beta.weight
[0m[34m0.01.088.981[0m [33mD create_tensor: loading tensor blk.62.ssm_alpha.weight
[0m[34m0.01.088.984[0m [33mD create_tensor: loading tensor blk.62.ssm_norm.weight
[0m[34m0.01.088.987[0m [33mD create_tensor: loading tensor blk.62.ssm_out.weight
[0m[34m0.01.088.990[0m [33mD create_tensor: loading tensor blk.62.ffn_gate.weight
[0m[34m0.01.088.993[0m [33mD create_tensor: loading tensor blk.62.ffn_down.weight
[0m[34m0.01.088.996[0m [33mD create_tensor: loading tensor blk.62.ffn_up.weight
[0m[34m0.01.088.999[0m [33mD create_tensor: loading tensor blk.63.attn_norm.weight
[0m[34m0.01.089.003[0m [33mD create_tensor: loading tensor blk.63.post_attention_norm.weight
[0m[34m0.01.089.007[0m [33mD create_tensor: loading tensor blk.63.attn_q.weight
[0m[34m0.01.089.010[0m [33mD create_tensor: loading tensor blk.63.attn_k.weight
[0m[34m0.01.089.014[0m [33mD create_tensor: loading tensor blk.63.attn_v.weight
[0m[34m0.01.089.021[0m [33mD create_tensor: loading tensor blk.63.attn_output.weight
[0m[34m0.01.089.024[0m [33mD create_tensor: loading tensor blk.63.attn_q_norm.weight
[0m[34m0.01.089.027[0m [33mD create_tensor: loading tensor blk.63.attn_k_norm.weight
[0m[34m0.01.089.030[0m [33mD create_tensor: loading tensor blk.63.ffn_gate.weight
[0m[34m0.01.089.033[0m [33mD create_tensor: loading tensor blk.63.ffn_down.weight
[0m[34m0.01.089.036[0m [33mD create_tensor: loading tensor blk.63.ffn_up.weight
[0m[34m0.01.089.039[0m [33mD create_tensor: loading tensor blk.64.attn_norm.weight
[0m[34m0.01.089.044[0m [33mD create_tensor: loading tensor blk.64.post_attention_norm.weight
[0m[34m0.01.089.049[0m [33mD create_tensor: loading tensor blk.64.attn_q.weight
[0m[34m0.01.089.053[0m [33mD create_tensor: loading tensor blk.64.attn_k.weight
[0m[34m0.01.089.056[0m [33mD create_tensor: loading tensor blk.64.attn_v.weight
[0m[34m0.01.089.063[0m [33mD create_tensor: loading tensor blk.64.attn_output.weight
[0m[34m0.01.089.067[0m [33mD create_tensor: loading tensor blk.64.attn_q_norm.weight
[0m[34m0.01.089.070[0m [33mD create_tensor: loading tensor blk.64.attn_k_norm.weight
[0m[34m0.01.089.073[0m [33mD create_tensor: loading tensor blk.64.ffn_gate.weight
[0m[34m0.01.089.076[0m [33mD create_tensor: loading tensor blk.64.ffn_down.weight
[0m[34m0.01.089.080[0m [33mD create_tensor: loading tensor blk.64.ffn_up.weight
[0m[34m0.01.089.083[0m [33mD create_tensor: loading tensor blk.64.nextn.eh_proj.weight
[0m[34m0.01.089.088[0m [33mD create_tensor: loading tensor blk.64.nextn.enorm.weight
[0m[34m0.01.089.091[0m [33mD create_tensor: loading tensor blk.64.nextn.hnorm.weight
[0m[34m0.01.089.098[0m [33mD create_tensor: loading tensor blk.64.nextn.shared_head_norm.weight
[0m[34m0.01.090.114[0m [33mD done_getting_tensors: tensor 'token_embd.weight' (q4_K) (and 0 others) cannot be used with preferred buffer type SYCL_Host, using CPU instead
[0m[34m0.05.439.343[0m [32mI [0mload_tensors: offloading output layer to GPU
[34m0.05.439.350[0m [32mI [0mload_tensors: offloading 64 repeating layers to GPU
[34m0.05.439.350[0m [32mI [0mload_tensors: offloaded 66/66 layers to GPU
[34m0.05.439.354[0m [32mI [0mload_tensors:   CPU_Mapped model buffer size =   682.03 MiB
[34m0.05.439.355[0m [32mI [0mload_tensors:        SYCL0 model buffer size = 16386.94 MiB
.............................................................................................
[34m0.12.520.534[0m [32mI [0mcommon_init_result: added <|endoftext|> logit bias = -inf
[34m0.12.520.536[0m [32mI [0mcommon_init_result: added <|im_end|> logit bias = -inf
[34m0.12.520.537[0m [32mI [0mcommon_init_result: added <|fim_pad|> logit bias = -inf
[34m0.12.520.537[0m [32mI [0mcommon_init_result: added <|repo_name|> logit bias = -inf
[34m0.12.520.537[0m [32mI [0mcommon_init_result: added <|file_sep|> logit bias = -inf
[34m0.12.520.787[0m [32mI [0mllama_context: constructing llama_context
[34m0.12.520.789[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.12.520.789[0m [32mI [0mllama_context: n_ctx         = 205312
[34m0.12.520.789[0m [32mI [0mllama_context: n_ctx_seq     = 205312
[34m0.12.520.789[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.12.520.789[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.12.520.789[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.12.520.790[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.12.520.790[0m [32mI [0mllama_context: kv_unified    = false
[34m0.12.520.791[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.12.520.792[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.12.520.792[0m [32mI [0mllama_context: n_rs_seq      = 4
[34m0.12.520.792[0m [35mW llama_context: n_ctx_seq (205312) < n_ctx_train (262144) -- the full capacity of the model will not be utilized
[0m[34m0.12.520.868[0m [33mD set_abort_callback: call
[0m[34m0.12.520.914[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.12.522.387[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.12.522.388[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.12.522.388[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.12.522.391[0m [33mD llama_kv_cache: layer   3: dev = SYCL0
[0m[34m0.12.522.394[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.12.522.395[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.12.522.395[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.12.522.395[0m [33mD llama_kv_cache: layer   7: dev = SYCL0
[0m[34m0.12.522.396[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.12.522.396[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.12.522.396[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.12.522.396[0m [33mD llama_kv_cache: layer  11: dev = SYCL0
[0m[34m0.12.522.398[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.12.522.398[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.12.522.398[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.12.522.398[0m [33mD llama_kv_cache: layer  15: dev = SYCL0
[0m[34m0.12.522.399[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.12.522.399[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.12.522.399[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.12.522.399[0m [33mD llama_kv_cache: layer  19: dev = SYCL0
[0m[34m0.12.522.400[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.12.522.400[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.12.522.400[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.12.522.400[0m [33mD llama_kv_cache: layer  23: dev = SYCL0
[0m[34m0.12.522.401[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.12.522.401[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.12.522.401[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.12.522.401[0m [33mD llama_kv_cache: layer  27: dev = SYCL0
[0m[34m0.12.522.401[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.12.522.401[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.12.522.401[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.12.522.401[0m [33mD llama_kv_cache: layer  31: dev = SYCL0
[0m[34m0.12.522.402[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.12.522.402[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.12.522.402[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.12.522.403[0m [33mD llama_kv_cache: layer  35: dev = SYCL0
[0m[34m0.12.522.403[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.12.522.404[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.12.522.404[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.12.522.404[0m [33mD llama_kv_cache: layer  39: dev = SYCL0
[0m[34m0.12.522.404[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.12.522.404[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.12.522.404[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.12.522.404[0m [33mD llama_kv_cache: layer  43: dev = SYCL0
[0m[34m0.12.522.405[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.12.522.405[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.12.522.405[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.12.522.405[0m [33mD llama_kv_cache: layer  47: dev = SYCL0
[0m[34m0.12.522.405[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.12.522.406[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.12.522.406[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.12.522.406[0m [33mD llama_kv_cache: layer  51: dev = SYCL0
[0m[34m0.12.522.406[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.12.522.407[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.12.522.407[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.12.522.407[0m [33mD llama_kv_cache: layer  55: dev = SYCL0
[0m[34m0.12.522.407[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.12.522.408[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.12.522.408[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.12.522.408[0m [33mD llama_kv_cache: layer  59: dev = SYCL0
[0m[34m0.12.522.408[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.12.522.408[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.12.522.408[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.12.522.408[0m [33mD llama_kv_cache: layer  63: dev = SYCL0
[0m[34m0.12.522.409[0m [33mD llama_kv_cache: layer  64: filtered
[0m[34m0.12.524.235[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size = 12832.00 MiB
[34m0.12.615.131[0m [32mI [0mllama_kv_cache: size = 12832.00 MiB (205312 cells,  16 layers,  1/1 seqs), K (f16): 6416.00 MiB, V (f16): 6416.00 MiB
[34m0.12.615.133[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.12.615.133[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.12.615.135[0m [33mD llama_memory_recurrent, layer   0: dev = SYCL0
[0m[34m0.12.615.137[0m [33mD llama_memory_recurrent, layer   1: dev = SYCL0
[0m[34m0.12.615.137[0m [33mD llama_memory_recurrent, layer   2: dev = SYCL0
[0m[34m0.12.615.137[0m [33mD llama_memory_recurrent: layer   3: skipped
[0m[34m0.12.615.138[0m [33mD llama_memory_recurrent, layer   4: dev = SYCL0
[0m[34m0.12.615.138[0m [33mD llama_memory_recurrent, layer   5: dev = SYCL0
[0m[34m0.12.615.138[0m [33mD llama_memory_recurrent, layer   6: dev = SYCL0
[0m[34m0.12.615.139[0m [33mD llama_memory_recurrent: layer   7: skipped
[0m[34m0.12.615.139[0m [33mD llama_memory_recurrent, layer   8: dev = SYCL0
[0m[34m0.12.615.139[0m [33mD llama_memory_recurrent, layer   9: dev = SYCL0
[0m[34m0.12.615.139[0m [33mD llama_memory_recurrent, layer  10: dev = SYCL0
[0m[34m0.12.615.139[0m [33mD llama_memory_recurrent: layer  11: skipped
[0m[34m0.12.615.140[0m [33mD llama_memory_recurrent, layer  12: dev = SYCL0
[0m[34m0.12.615.140[0m [33mD llama_memory_recurrent, layer  13: dev = SYCL0
[0m[34m0.12.615.140[0m [33mD llama_memory_recurrent, layer  14: dev = SYCL0
[0m[34m0.12.615.140[0m [33mD llama_memory_recurrent: layer  15: skipped
[0m[34m0.12.615.140[0m [33mD llama_memory_recurrent, layer  16: dev = SYCL0
[0m[34m0.12.615.141[0m [33mD llama_memory_recurrent, layer  17: dev = SYCL0
[0m[34m0.12.615.141[0m [33mD llama_memory_recurrent, layer  18: dev = SYCL0
[0m[34m0.12.615.141[0m [33mD llama_memory_recurrent: layer  19: skipped
[0m[34m0.12.615.141[0m [33mD llama_memory_recurrent, layer  20: dev = SYCL0
[0m[34m0.12.615.142[0m [33mD llama_memory_recurrent, layer  21: dev = SYCL0
[0m[34m0.12.615.142[0m [33mD llama_memory_recurrent, layer  22: dev = SYCL0
[0m[34m0.12.615.142[0m [33mD llama_memory_recurrent: layer  23: skipped
[0m[34m0.12.615.142[0m [33mD llama_memory_recurrent, layer  24: dev = SYCL0
[0m[34m0.12.615.142[0m [33mD llama_memory_recurrent, layer  25: dev = SYCL0
[0m[34m0.12.615.142[0m [33mD llama_memory_recurrent, layer  26: dev = SYCL0
[0m[34m0.12.615.143[0m [33mD llama_memory_recurrent: layer  27: skipped
[0m[34m0.12.615.143[0m [33mD llama_memory_recurrent, layer  28: dev = SYCL0
[0m[34m0.12.615.143[0m [33mD llama_memory_recurrent, layer  29: dev = SYCL0
[0m[34m0.12.615.143[0m [33mD llama_memory_recurrent, layer  30: dev = SYCL0
[0m[34m0.12.615.144[0m [33mD llama_memory_recurrent: layer  31: skipped
[0m[34m0.12.615.144[0m [33mD llama_memory_recurrent, layer  32: dev = SYCL0
[0m[34m0.12.615.144[0m [33mD llama_memory_recurrent, layer  33: dev = SYCL0
[0m[34m0.12.615.144[0m [33mD llama_memory_recurrent, layer  34: dev = SYCL0
[0m[34m0.12.615.144[0m [33mD llama_memory_recurrent: layer  35: skipped
[0m[34m0.12.615.144[0m [33mD llama_memory_recurrent, layer  36: dev = SYCL0
[0m[34m0.12.615.145[0m [33mD llama_memory_recurrent, layer  37: dev = SYCL0
[0m[34m0.12.615.145[0m [33mD llama_memory_recurrent, layer  38: dev = SYCL0
[0m[34m0.12.615.145[0m [33mD llama_memory_recurrent: layer  39: skipped
[0m[34m0.12.615.145[0m [33mD llama_memory_recurrent, layer  40: dev = SYCL0
[0m[34m0.12.615.146[0m [33mD llama_memory_recurrent, layer  41: dev = SYCL0
[0m[34m0.12.615.146[0m [33mD llama_memory_recurrent, layer  42: dev = SYCL0
[0m[34m0.12.615.147[0m [33mD llama_memory_recurrent: layer  43: skipped
[0m[34m0.12.615.147[0m [33mD llama_memory_recurrent, layer  44: dev = SYCL0
[0m[34m0.12.615.147[0m [33mD llama_memory_recurrent, layer  45: dev = SYCL0
[0m[34m0.12.615.147[0m [33mD llama_memory_recurrent, layer  46: dev = SYCL0
[0m[34m0.12.615.147[0m [33mD llama_memory_recurrent: layer  47: skipped
[0m[34m0.12.615.147[0m [33mD llama_memory_recurrent, layer  48: dev = SYCL0
[0m[34m0.12.615.148[0m [33mD llama_memory_recurrent, layer  49: dev = SYCL0
[0m[34m0.12.615.148[0m [33mD llama_memory_recurrent, layer  50: dev = SYCL0
[0m[34m0.12.615.148[0m [33mD llama_memory_recurrent: layer  51: skipped
[0m[34m0.12.615.148[0m [33mD llama_memory_recurrent, layer  52: dev = SYCL0
[0m[34m0.12.615.148[0m [33mD llama_memory_recurrent, layer  53: dev = SYCL0
[0m[34m0.12.615.149[0m [33mD llama_memory_recurrent, layer  54: dev = SYCL0
[0m[34m0.12.615.149[0m [33mD llama_memory_recurrent: layer  55: skipped
[0m[34m0.12.615.149[0m [33mD llama_memory_recurrent, layer  56: dev = SYCL0
[0m[34m0.12.615.149[0m [33mD llama_memory_recurrent, layer  57: dev = SYCL0
[0m[34m0.12.615.159[0m [33mD llama_memory_recurrent, layer  58: dev = SYCL0
[0m[34m0.12.615.159[0m [33mD llama_memory_recurrent: layer  59: skipped
[0m[34m0.12.615.159[0m [33mD llama_memory_recurrent, layer  60: dev = SYCL0
[0m[34m0.12.615.160[0m [33mD llama_memory_recurrent, layer  61: dev = SYCL0
[0m[34m0.12.615.160[0m [33mD llama_memory_recurrent, layer  62: dev = SYCL0
[0m[34m0.12.615.160[0m [33mD llama_memory_recurrent: layer  63: skipped
[0m[34m0.12.615.160[0m [33mD llama_memory_recurrent: layer  64: skipped
[0m[34m0.12.621.024[0m [32mI [0mllama_memory_recurrent:      SYCL0 RS buffer size =   748.12 MiB
[34m0.12.621.039[0m [32mI [0mllama_memory_recurrent: size =  748.12 MiB (     1 cells,  65 layers,  1 seqs  4 rs_seq), R (f32):   28.12 MiB, S (f32):  720.00 MiB
[34m0.12.621.040[0m [33mD llama_context: enumerating backends
[0m[34m0.12.621.044[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.12.621.045[0m [32mI [0msched_reserve: reserving ...
[34m0.12.621.046[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.12.623.445[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.12.623.454[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.12.623.455[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.12.624.644[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.12.624.647[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.12.624.647[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.12.625.319[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.12.625.321[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.12.625.985[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.12.625.987[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.12.627.312[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.12.628.316[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.12.629.308[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   657.52 MiB
[34m0.12.629.310[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   421.02 MiB
[34m0.12.629.310[0m [32mI [0msched_reserve: graph nodes  = 4904
[34m0.12.629.310[0m [32mI [0msched_reserve: graph splits = 2
[34m0.12.629.311[0m [32mI [0msched_reserve: reserve took 8.27 ms, sched copies = 1
[34m0.12.629.399[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.12.629.400[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.12.629.401[0m [32mI [0mcommon_init_from_params: warming up the model with an empty run - please wait ... (--no-warmup to disable)
[34m0.12.629.402[0m [33mD set_warmup: value = 1
[0m[34m0.12.629.441[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=2, n_outputs=1)
[34m0.12.629.828[0m [32mI [0m[MTP-DIAG] graph build time: 0.384 ms
[34m0.12.630.317[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.487 ms
[34m0.12.630.433[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.114 ms, reused=0
[34m0.39.969.331[0m [32mI [0m[MTP-DIAG] graph compute time: 27338.892 ms
[34m0.40.142.326[0m [33mD set_warmup: value = 0
[0m[34m0.40.145.607[0m [32mI [0msrv    load_model: creating MTP draft context against the target model '/home/user/models/Qwen3.6-27B-UD-Q4_K_XL-MTP.gguf'
[34m0.40.145.638[0m [32mI [0mllama_context: constructing llama_context
[34m0.40.145.640[0m [32mI [0mllama_context: n_seq_max     = 1
[34m0.40.145.640[0m [32mI [0mllama_context: n_ctx         = 262144
[34m0.40.145.640[0m [32mI [0mllama_context: n_ctx_seq     = 262144
[34m0.40.145.640[0m [32mI [0mllama_context: n_batch       = 2048
[34m0.40.145.640[0m [32mI [0mllama_context: n_ubatch      = 512
[34m0.40.145.640[0m [32mI [0mllama_context: causal_attn   = 1
[34m0.40.145.641[0m [32mI [0mllama_context: flash_attn    = auto
[34m0.40.145.641[0m [32mI [0mllama_context: kv_unified    = false
[34m0.40.145.643[0m [32mI [0mllama_context: freq_base     = 10000000.0
[34m0.40.145.643[0m [32mI [0mllama_context: freq_scale    = 1
[34m0.40.145.644[0m [32mI [0mllama_context: n_rs_seq      = 0
[34m0.40.145.652[0m [33mD set_abort_callback: call
[0m[34m0.40.145.708[0m [32mI [0mllama_context:  SYCL_Host  output buffer size =     0.95 MiB
[34m0.40.146.961[0m [33mD llama_kv_cache: layer   0: filtered
[0m[34m0.40.146.962[0m [33mD llama_kv_cache: layer   1: filtered
[0m[34m0.40.146.962[0m [33mD llama_kv_cache: layer   2: filtered
[0m[34m0.40.146.962[0m [33mD llama_kv_cache: layer   3: filtered
[0m[34m0.40.146.963[0m [33mD llama_kv_cache: layer   4: filtered
[0m[34m0.40.146.963[0m [33mD llama_kv_cache: layer   5: filtered
[0m[34m0.40.146.964[0m [33mD llama_kv_cache: layer   6: filtered
[0m[34m0.40.146.964[0m [33mD llama_kv_cache: layer   7: filtered
[0m[34m0.40.146.964[0m [33mD llama_kv_cache: layer   8: filtered
[0m[34m0.40.146.964[0m [33mD llama_kv_cache: layer   9: filtered
[0m[34m0.40.146.964[0m [33mD llama_kv_cache: layer  10: filtered
[0m[34m0.40.146.964[0m [33mD llama_kv_cache: layer  11: filtered
[0m[34m0.40.146.964[0m [33mD llama_kv_cache: layer  12: filtered
[0m[34m0.40.146.964[0m [33mD llama_kv_cache: layer  13: filtered
[0m[34m0.40.146.964[0m [33mD llama_kv_cache: layer  14: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  15: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  16: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  17: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  18: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  19: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  20: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  21: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  22: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  23: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  24: filtered
[0m[34m0.40.146.965[0m [33mD llama_kv_cache: layer  25: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  26: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  27: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  28: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  29: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  30: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  31: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  32: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  33: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  34: filtered
[0m[34m0.40.146.966[0m [33mD llama_kv_cache: layer  35: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  36: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  37: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  38: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  39: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  40: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  41: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  42: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  43: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  44: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  45: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  46: filtered
[0m[34m0.40.146.967[0m [33mD llama_kv_cache: layer  47: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  48: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  49: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  50: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  51: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  52: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  53: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  54: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  55: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  56: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  57: filtered
[0m[34m0.40.146.968[0m [33mD llama_kv_cache: layer  58: filtered
[0m[34m0.40.146.969[0m [33mD llama_kv_cache: layer  59: filtered
[0m[34m0.40.146.969[0m [33mD llama_kv_cache: layer  60: filtered
[0m[34m0.40.146.969[0m [33mD llama_kv_cache: layer  61: filtered
[0m[34m0.40.146.969[0m [33mD llama_kv_cache: layer  62: filtered
[0m[34m0.40.146.969[0m [33mD llama_kv_cache: layer  63: filtered
[0m[34m0.40.146.971[0m [33mD llama_kv_cache: layer  64: dev = SYCL0
[0m[34m0.40.147.183[0m [32mI [0mllama_kv_cache:      SYCL0 KV buffer size =  1024.00 MiB
[34m0.40.154.866[0m [32mI [0mllama_kv_cache: size = 1024.00 MiB (262144 cells,   1 layers,  1/1 seqs), K (f16):  512.00 MiB, V (f16):  512.00 MiB
[34m0.40.154.867[0m [32mI [0mllama_kv_cache: attn_rot_k = 0, n_embd_head_k_all = 256
[34m0.40.154.867[0m [32mI [0mllama_kv_cache: attn_rot_v = 0, n_embd_head_k_all = 256
[34m0.40.154.868[0m [33mD llama_context: enumerating backends
[0m[34m0.40.154.869[0m [33mD llama_context: backend_ptrs.size() = 2
[0m[34m0.40.154.870[0m [32mI [0msched_reserve: reserving ...
[34m0.40.154.870[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.40.157.588[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.40.157.591[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.40.157.591[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.40.157.659[0m [32mI [0msched_reserve: Flash Attention was auto, set to enabled
[34m0.40.157.659[0m [32mI [0msched_reserve: resolving fused Gated Delta Net support:
[34m0.40.157.659[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.40.157.708[0m [32mI [0msched_reserve: fused Gated Delta Net (autoregressive) enabled
[34m0.40.157.709[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =   16, n_seqs =  1, n_outputs =   16
[0m[34m0.40.157.744[0m [32mI [0msched_reserve: fused Gated Delta Net (chunked) enabled
[34m0.40.157.744[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.40.157.974[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.40.158.032[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.40.158.073[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   824.02 MiB
[34m0.40.158.074[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.40.158.074[0m [32mI [0msched_reserve: graph nodes  = 51
[34m0.40.158.074[0m [32mI [0msched_reserve: graph splits = 2
[34m0.40.158.075[0m [32mI [0msched_reserve: reserve took 3.20 ms, sched copies = 1
[34m0.40.167.201[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=2, n_outputs=1)
[34m0.40.167.219[0m [32mI [0m[MTP-DIAG] graph build time: 0.014 ms
[34m0.40.167.230[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.011 ms
[34m0.40.167.241[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.010 ms, reused=0
[34m0.40.167.662[0m [32mI [0m[MTP-DIAG] graph compute time: 0.420 ms
[34m0.40.172.949[0m [32mI [0msrv    load_model: initializing slots, n_slots = 1
[34m0.40.183.710[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 1)
[34m0.40.183.719[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.007 ms, reused=1
[34m0.40.191.559[0m [32mI [0m[MTP-DIAG] graph compute time: 7.838 ms
[34m0.40.340.512[0m [32mI [0mcommon_context_can_seq_rm: the context supports bounded partial sequence removal
[34m0.40.354.572[0m [32mI [0mcommon_speculative_impl_draft_mtp: adding speculative implementation 'draft-mtp'
[34m0.40.354.574[0m [32mI [0mcommon_speculative_impl_draft_mtp: - n_max=4, n_min=0, p_min=0.00, n_embd=5120, backend_sampling=1
[34m0.40.354.575[0m [32mI [0mcommon_speculative_impl_draft_mtp: - gpu_layers=-1, cache_k=f16, cache_v=f16, ctx_tgt=yes, ctx_dft=yes, devices=[default]
[34m0.40.354.652[0m [33mD set_sampler: seq_id = 0, sampler = 0x2ae23aa0
[0m[34m0.40.354.671[0m [35mW llama_sampler_backend_support: device 'SYCL0' does not have support for op GET_ROWS needed for sampler 'top-k'
[0m[34m0.40.354.673[0m [33mD set_embeddings_pre_norm: value = 1, masked = 0
[0m[34m0.40.354.673[0m [33mD set_embeddings_pre_norm: value = 1, masked = 1
[0m[34m0.40.354.680[0m [32mI [0msrv    load_model: speculative decoding context initialized
[34m0.40.354.680[0m [32mI [0mslot   load_model: id  0 | task -1 | new slot, n_ctx = 205312
[34m0.40.354.682[0m [33mD slot        reset: id  0 | task -1 | 
[0m[34m0.40.354.725[0m [32mI [0msrv    load_model: prompt cache is enabled, size limit: 8192 MiB
[34m0.40.354.750[0m [32mI [0msrv    load_model: use `--cache-ram 0` to disable the prompt cache
[34m0.40.354.751[0m [32mI [0msrv    load_model: for more info see https://github.com/ggml-org/llama.cpp/pull/16391
[34m0.40.354.972[0m [35mW srv          init: --cache-idle-slots requires --kv-unified, disabling
[0m[34m0.40.358.912[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.40.358.965[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.40.358.965[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.40.360.831[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.40.362.088[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.40.363.717[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.40.364.535[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.40.367.498[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.40.368.305[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.40.368.306[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.40.368.306[0m [33mD reasoning_start: '<think>
'
[0m[34m0.40.368.306[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.40.368.307[0m [33mD content_mode: PLAIN
[0m[34m0.40.368.307[0m [33mD content_start: ''
[0m[34m0.40.368.307[0m [33mD content_end: ''
[0m[34m0.40.368.307[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.40.368.307[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.40.368.307[0m [33mD supports_tools: true
[0m[34m0.40.368.307[0m [33mD supports_parallel_calls: true
[0m[34m0.40.368.307[0m [33mD tool_section_start: ''
[0m[34m0.40.368.307[0m [33mD tool_section_end: ''
[0m[34m0.40.368.307[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.40.368.308[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.40.368.308[0m [33mD func_name_prefix: '<function='
[0m[34m0.40.368.308[0m [33mD func_name_suffix: '>
'
[0m[34m0.40.368.308[0m [33mD func_close: '</function>
'
[0m[34m0.40.368.308[0m [33mD call_id_prefix: ''
[0m[34m0.40.368.308[0m [33mD call_id_suffix: ''
[0m[34m0.40.368.308[0m [33mD call_id_pos: 'NONE'
[0m[34m0.40.368.308[0m [33mD args_start: ''
[0m[34m0.40.368.308[0m [33mD args_end: ''
[0m[34m0.40.368.308[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.40.368.308[0m [33mD arg_name_suffix: '>
'
[0m[34m0.40.368.309[0m [33mD arg_value_prefix: ''
[0m[34m0.40.368.309[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.40.368.309[0m [33mD name_field: 'name'
[0m[34m0.40.368.309[0m [33mD args_field: 'arguments'
[0m[34m0.40.368.309[0m [33mD id_field: ''
[0m[34m0.40.368.309[0m [33mD gen_id_field: ''
[0m[34m0.40.368.309[0m [33mD parameter_order: ''
[0m[34m0.40.368.309[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.40.369.770[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Epsilon, Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.40.369.774[0m [32mI [0minit: chat template, example_format: '<|im_start|>system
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
[34m0.40.369.791[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.40.369.791[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.40.369.791[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.40.371.242[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.40.372.487[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.40.374.125[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.40.374.953[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.40.377.929[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.40.378.748[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.40.378.749[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.40.378.749[0m [33mD reasoning_start: '<think>
'
[0m[34m0.40.378.749[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.40.378.749[0m [33mD content_mode: PLAIN
[0m[34m0.40.378.749[0m [33mD content_start: ''
[0m[34m0.40.378.749[0m [33mD content_end: ''
[0m[34m0.40.378.749[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.40.378.750[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.40.378.750[0m [33mD supports_tools: true
[0m[34m0.40.378.750[0m [33mD supports_parallel_calls: true
[0m[34m0.40.378.750[0m [33mD tool_section_start: ''
[0m[34m0.40.378.750[0m [33mD tool_section_end: ''
[0m[34m0.40.378.750[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.40.378.750[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.40.378.750[0m [33mD func_name_prefix: '<function='
[0m[34m0.40.378.750[0m [33mD func_name_suffix: '>
'
[0m[34m0.40.378.750[0m [33mD func_close: '</function>
'
[0m[34m0.40.378.751[0m [33mD call_id_prefix: ''
[0m[34m0.40.378.751[0m [33mD call_id_suffix: ''
[0m[34m0.40.378.751[0m [33mD call_id_pos: 'NONE'
[0m[34m0.40.378.751[0m [33mD args_start: ''
[0m[34m0.40.378.751[0m [33mD args_end: ''
[0m[34m0.40.378.751[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.40.378.751[0m [33mD arg_name_suffix: '>
'
[0m[34m0.40.378.751[0m [33mD arg_value_prefix: ''
[0m[34m0.40.378.751[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.40.378.752[0m [33mD name_field: 'name'
[0m[34m0.40.378.752[0m [33mD args_field: 'arguments'
[0m[34m0.40.378.752[0m [33mD id_field: ''
[0m[34m0.40.378.752[0m [33mD gen_id_field: ''
[0m[34m0.40.378.752[0m [33mD parameter_order: ''
[0m[34m0.40.378.752[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.40.379.305[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.40.379.308[0m [32mI [0msrv          init: init: chat template, thinking = 1
[34m0.40.379.570[0m [33mD que    start_loop: processing new tasks
[0m[34m0.40.379.575[0m [33mD que    start_loop: update slots
[0m[34m0.40.379.588[0m [32mI [0msrv  update_slots: all slots are idle
[34m0.40.379.589[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.40.379.790[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.40.379.790[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.40.379.791[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.40.381.280[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.40.382.520[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.40.384.163[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.40.384.983[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.40.387.965[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.40.388.791[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.40.388.792[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.40.388.792[0m [33mD reasoning_start: '<think>
'
[0m[34m0.40.388.792[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.40.388.793[0m [33mD content_mode: PLAIN
[0m[34m0.40.388.793[0m [33mD content_start: ''
[0m[34m0.40.388.793[0m [33mD content_end: ''
[0m[34m0.40.388.793[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.40.388.793[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.40.388.793[0m [33mD supports_tools: true
[0m[34m0.40.388.793[0m [33mD supports_parallel_calls: true
[0m[34m0.40.388.793[0m [33mD tool_section_start: ''
[0m[34m0.40.388.793[0m [33mD tool_section_end: ''
[0m[34m0.40.388.794[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.40.388.794[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.40.388.794[0m [33mD func_name_prefix: '<function='
[0m[34m0.40.388.794[0m [33mD func_name_suffix: '>
'
[0m[34m0.40.388.794[0m [33mD func_close: '</function>
'
[0m[34m0.40.388.794[0m [33mD call_id_prefix: ''
[0m[34m0.40.388.794[0m [33mD call_id_suffix: ''
[0m[34m0.40.388.794[0m [33mD call_id_pos: 'NONE'
[0m[34m0.40.388.799[0m [33mD args_start: ''
[0m[34m0.40.388.799[0m [33mD args_end: ''
[0m[34m0.40.388.799[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.40.388.800[0m [33mD arg_name_suffix: '>
'
[0m[34m0.40.388.800[0m [33mD arg_value_prefix: ''
[0m[34m0.40.388.800[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.40.388.800[0m [33mD name_field: 'name'
[0m[34m0.40.388.800[0m [33mD args_field: 'arguments'
[0m[34m0.40.388.800[0m [33mD id_field: ''
[0m[34m0.40.388.800[0m [33mD gen_id_field: ''
[0m[34m0.40.388.800[0m [33mD parameter_order: ''
[0m[34m0.40.388.801[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.40.389.349[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.40.389.367[0m [33mD common_chat_templates_apply_jinja: using differential autoparser
[0m[34m0.40.389.368[0m [33mD [1m[38;5;126m=== Starting differential analysis ===
[0m[0m[34m0.40.389.368[0m [33mD [1m[38;5;214mPhase 1: Reasoning analysis
[0m[0m[34m0.40.390.864[0m [33mD [1m[38;5;214mPhase 2: Content analysis
[0m[0m[34m0.40.392.150[0m [33mD [1m[38;5;214mPhase 3: Tool call analysis
[0m[0m[34m0.40.393.850[0m [33mD [1m[38;5;214mPhase 3a: Function call analysis
[0m[0m[34m0.40.394.694[0m [33mD [1m[38;5;214mPhase 3b: Argument analysis
[0m[0m[34m0.40.397.780[0m [33mD [1m[38;5;214mPhase 3c: Call id analysis
[0m[0m[34m0.40.398.608[0m [33mD 
--- Reasoning & Content Structure ---
[0m[34m0.40.398.609[0m [33mD reasoning_mode: TAG_BASED
[0m[34m0.40.398.609[0m [33mD reasoning_start: '<think>
'
[0m[34m0.40.398.609[0m [33mD reasoning_end: '
</think>

'
[0m[34m0.40.398.609[0m [33mD content_mode: PLAIN
[0m[34m0.40.398.610[0m [33mD content_start: ''
[0m[34m0.40.398.610[0m [33mD content_end: ''
[0m[34m0.40.398.610[0m [33mD 
--- Tool Call Structure ---
[0m[34m0.40.398.610[0m [33mD tool_mode: TAG_WITH_TAGGED
[0m[34m0.40.398.610[0m [33mD supports_tools: true
[0m[34m0.40.398.610[0m [33mD supports_parallel_calls: true
[0m[34m0.40.398.611[0m [33mD tool_section_start: ''
[0m[34m0.40.398.611[0m [33mD tool_section_end: ''
[0m[34m0.40.398.611[0m [33mD per_call_start: '<tool_call>
'
[0m[34m0.40.398.611[0m [33mD per_call_end: '</tool_call>'
[0m[34m0.40.398.611[0m [33mD func_name_prefix: '<function='
[0m[34m0.40.398.611[0m [33mD func_name_suffix: '>
'
[0m[34m0.40.398.611[0m [33mD func_close: '</function>
'
[0m[34m0.40.398.611[0m [33mD call_id_prefix: ''
[0m[34m0.40.398.611[0m [33mD call_id_suffix: ''
[0m[34m0.40.398.612[0m [33mD call_id_pos: 'NONE'
[0m[34m0.40.398.612[0m [33mD args_start: ''
[0m[34m0.40.398.612[0m [33mD args_end: ''
[0m[34m0.40.398.612[0m [33mD arg_name_prefix: '<parameter='
[0m[34m0.40.398.612[0m [33mD arg_name_suffix: '>
'
[0m[34m0.40.398.612[0m [33mD arg_value_prefix: ''
[0m[34m0.40.398.612[0m [33mD arg_value_suffix: '</parameter>
'
[0m[34m0.40.398.612[0m [33mD name_field: 'name'
[0m[34m0.40.398.612[0m [33mD args_field: 'arguments'
[0m[34m0.40.398.612[0m [33mD id_field: ''
[0m[34m0.40.398.612[0m [33mD gen_id_field: ''
[0m[34m0.40.398.612[0m [33mD parameter_order: ''
[0m[34m0.40.398.613[0m [33mD [1m[38;5;126m=== Differential analysis complete ===
[0m[0m[34m0.40.399.153[0m [33mD common_chat_templates_apply_jinja: generated parser:
Sequence(Literal(<|im_start|>assistant
), Space, Repetition(Sequence(Epsilon, Literal(<think>), Repetition(Literal(
), 0, 1), Tag(reasoning, Until(</think>)), Epsilon, Repetition(Literal(
), 0, 1), Literal(</think>), Repetition(Literal(
), 0, 1), Repetition(Literal(
), 0, 1)), 0, 1), Tag(content, Until()), End)

parser generation prompt: <|im_start|>assistant
<think>

[0m[34m0.40.399.462[0m [33mD res  add_waiting_: add task 0 to waiting list. current waiting = 0 (before add)
[0m[34m0.40.399.465[0m [33mD que          post: new task, id = 0, front = 0
[0m[34m0.40.399.705[0m [32mI [0mslot get_availabl: id  0 | task -1 | selected slot by LRU, t_last = -1
[34m0.40.399.707[0m [32mI [0msrv  get_availabl: updating prompt cache
[34m0.40.399.765[0m [32mI [0msrv          load:  - looking for better prompt, base f_keep = -1.000, sim = 0.000
[34m0.40.399.768[0m [32mI [0msrv        update:  - cache state: 0 prompts, 0.000 MiB (limits: 8192.000 MiB, 205312 tokens, 8589934592 est)
[34m0.40.399.769[0m [32mI [0msrv  get_availabl: prompt cache update took 0.06 ms
[34m0.40.399.821[0m [33mD slot launch_slot_: id  0 | task -1 | launching slot : {"id":0,"n_ctx":205312,"speculative":true,"is_processing":false}
[0m[34m0.40.399.832[0m [33mD common_sampler_init: prefill token: 248045 = <|im_start|>
[0m[34m0.40.399.834[0m [33mD common_sampler_init: prefill token: 74455 = assistant
[0m[34m0.40.399.834[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.40.399.835[0m [33mD common_sampler_init: prefill token: 248068 = <think>
[0m[34m0.40.399.835[0m [33mD common_sampler_init: prefill token: 198 = 

[0m[34m0.40.399.847[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler chain: logits -> ?penalties -> ?dry -> ?top-n-sigma -> top-k -> ?typical -> top-p -> min-p -> ?xtc -> temp-ext -> dist 
[34m0.40.399.855[0m [32mI [0mslot launch_slot_: id  0 | task -1 | sampler params: 
	repeat_last_n = 64, repeat_penalty = 1.000, frequency_penalty = 0.000, presence_penalty = 0.000
	dry_multiplier = 0.000, dry_base = 1.750, dry_allowed_length = 2, dry_penalty_last_n = -1
	top_k = 40, top_p = 0.950, min_p = 0.050, xtc_probability = 0.000, xtc_threshold = 0.100, typical_p = 1.000, top_n_sigma = -1.000, temp = 0.800
	mirostat = 0, mirostat_lr = 0.100, mirostat_ent = 5.000, adaptive_target = -1.000, adaptive_decay = 0.900
[34m0.40.399.857[0m [32mI [0mslot launch_slot_: id  0 | task 0 | processing task, is_child = 0
[34m0.40.399.858[0m [33mD que    start_loop: update slots
[0m[34m0.40.399.859[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.40.399.866[0m [33mD que          post: new task, id = 1, front = 0
[0m[34m0.40.399.877[0m [32mI [0mslot update_slots: id  0 | task 0 | new prompt, n_ctx_slot = 205312, n_keep = 0, task.n_tokens = 18
[34m0.40.399.879[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 0, memory_seq_rm [0, end)
[34m0.40.400.157[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = -1, pos_max = -1
[0m[34m0.40.400.157[0m [33mD srv  update_slots: decoding batch, n_tokens = 14
[0m[34m0.40.400.159[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.40.400.159[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.40.400.160[0m [33mD set_embeddings: value = 0
[0m[34m0.40.400.195[0m [33mD output_reserve: reallocating output buffer from size 0.95 MiB to 40.95 MiB
[0m[34m0.40.410.517[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=14, n_outputs=0)
[34m0.40.411.019[0m [32mI [0m[MTP-DIAG] graph build time: 0.451 ms
[34m0.40.411.571[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.551 ms
[34m0.40.411.581[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.008 ms, reused=1
[34m0.47.772.981[0m [32mI [0m[MTP-DIAG] graph compute time: 7359.800 ms
[34m0.48.074.747[0m [32mI [0msched_reserve: reserving ...
[34m0.48.074.871[0m [33mD sched_reserve: max_nodes = 27712
[0m[34m0.48.094.203[0m [33mD sched_reserve: reserving full memory module
[0m[34m0.48.094.207[0m [33mD sched_reserve: worst-case: n_tokens = 512, n_seqs = 1, n_outputs = 1
[0m[34m0.48.094.207[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.48.095.038[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =    1, n_seqs =  1, n_outputs =    1
[0m[34m0.48.095.105[0m [33mD graph_reserve: reserving a graph for ubatch with n_tokens =  512, n_seqs =  1, n_outputs =  512
[0m[34m0.48.095.160[0m [32mI [0msched_reserve:      SYCL0 compute buffer size =   990.95 MiB
[34m0.48.095.161[0m [32mI [0msched_reserve:  SYCL_Host compute buffer size =   532.02 MiB
[34m0.48.095.161[0m [32mI [0msched_reserve: graph nodes  = 53
[34m0.48.095.161[0m [32mI [0msched_reserve: graph splits = 2
[34m0.48.095.162[0m [32mI [0msched_reserve: reserve took 20.41 ms, sched copies = 1
[34m0.48.095.634[0m [33mD output_reserve: reallocating output buffer from size 0.95 MiB to 3.81 MiB
[0m[34m0.48.096.659[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=14, n_outputs=0)
[34m0.48.096.766[0m [32mI [0m[MTP-DIAG] graph build time: 0.064 ms
[34m0.48.096.779[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.013 ms
[34m0.48.096.918[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.138 ms, reused=0
[34m0.48.116.803[0m [32mI [0m[MTP-DIAG] graph compute time: 19.881 ms
[34m0.51.677.784[0m [33mD srv  update_slots: run slots completed
[0m[34m0.51.677.919[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.51.677.919[0m [33mD que    start_loop: processing new tasks
[0m[34m0.51.678.028[0m [33mD que    start_loop: processing task, id = 1
[0m[34m0.51.678.104[0m [33mD que    start_loop: update slots
[0m[34m0.51.678.106[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.51.678.137[0m [33mD que          post: new task, id = 2, front = 0
[0m[34m0.51.678.214[0m [32mI [0mslot print_timing: id  0 | task 0 | prompt processing, n_tokens =     14, progress = 0.78, t =  11.28 s / 1.24 tokens per second
[34m0.51.678.216[0m [32mI [0mslot update_slots: id  0 | task 0 | cached n_tokens = 14, memory_seq_rm [14, end)
[34m0.51.685.511[0m [32mI [0mslot init_sampler: id  0 | task 0 | init sampler, took 0.39 ms, tokens: text = 18, total = 18
[34m0.51.685.514[0m [33mD slot update_slots: id  0 | task 0 | main/do_checkpoint = no, pos_min = 13, pos_max = 13
[0m[34m0.51.685.615[0m [33mD srv  update_slots: decoding batch, n_tokens = 4
[0m[34m0.51.685.717[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.51.685.718[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.51.685.770[0m [33mD set_embeddings: value = 0
[0m[34m0.51.687.691[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=4, n_outputs=1)
[34m0.51.694.673[0m [32mI [0m[MTP-DIAG] graph build time: 5.843 ms
[34m0.51.700.611[0m [32mI [0m[MTP-DIAG] graph alloc time: 5.936 ms
[34m0.51.700.798[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.185 ms, reused=1
[34m0.51.716.514[0m [32mI [0m[MTP-DIAG] graph compute time: 15.713 ms
[34m0.53.001.306[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=4, n_outputs=0)
[34m0.53.001.421[0m [32mI [0m[MTP-DIAG] graph build time: 0.038 ms
[34m0.53.001.445[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.024 ms
[34m0.53.001.455[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.009 ms, reused=0
[34m0.53.147.707[0m [32mI [0m[MTP-DIAG] graph compute time: 146.247 ms
[34m0.56.216.406[0m [33mD res          send: sending result for task id = 0
[0m[34m0.56.216.739[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m0.56.217.443[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 1, n_remaining = 15, next token: 90700 'Thinking'
[0m[34m0.56.217.445[0m [33mD srv  update_slots: run slots completed
[0m[34m0.56.217.502[0m [33mD que    start_loop: waiting for new tasks
[0m[34m0.56.217.503[0m [33mD que    start_loop: processing new tasks
[0m[34m0.56.217.509[0m [33mD que    start_loop: processing task, id = 2
[0m[34m0.56.217.648[0m [33mD que    start_loop: update slots
[0m[34m0.56.217.648[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m0.56.217.649[0m [33mD que          post: new task, id = 3, front = 0
[0m[34m0.56.217.758[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 14
[0m[34m0.56.222.018[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m0.56.226.207[0m [32mI [0m[MTP-DIAG] graph build time: 2.548 ms
[34m0.56.227.521[0m [32mI [0m[MTP-DIAG] graph alloc time: 1.312 ms
[34m0.56.228.026[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.503 ms, reused=0
[34m0.56.273.365[0m [32mI [0m[MTP-DIAG] graph compute time: 45.325 ms
[34m0.56.340.931[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   8340 (   0.999) ' Process'
[0m[34m0.56.341.026[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   1817 (   0.001) ' process'
[0m[34m0.56.341.115[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   7188 (   0.000) 'Process'
[0m[34m0.56.341.341[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 1)
[34m0.56.341.352[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.009 ms, reused=1
[34m0.56.342.513[0m [32mI [0m[MTP-DIAG] graph compute time: 1.160 ms
[34m0.56.345.315[0m [33mD  - seq_id 0, draft candidate   0, pos   1:     25 (   0.997) ':'
[0m[34m0.56.345.366[0m [33mD  - seq_id 0, draft candidate   1, pos   1:    198 (   0.002) '
'
[0m[34m0.56.345.450[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    271 (   0.000) '

'
[0m[34m0.56.345.479[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 2)
[34m0.56.345.484[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.004 ms, reused=1
[34m0.56.346.057[0m [32mI [0m[MTP-DIAG] graph compute time: 0.572 ms
[34m0.56.348.964[0m [33mD  - seq_id 0, draft candidate   0, pos   2:    271 (   0.986) '

'
[0m[34m0.56.348.965[0m [33mD  - seq_id 0, draft candidate   1, pos   2:    198 (   0.014) '
'
[0m[34m0.56.349.142[0m [33mD  - seq_id 0, draft candidate   2, pos   2:   1358 (   0.000) '


'
[0m[34m0.56.349.201[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 3)
[34m0.56.349.207[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.005 ms, reused=1
[34m0.56.349.644[0m [32mI [0m[MTP-DIAG] graph compute time: 0.436 ms
[34m0.56.352.381[0m [33mD  - seq_id 0, draft candidate   0, pos   3:     16 (   0.999) '1'
[0m[34m0.56.352.383[0m [33mD  - seq_id 0, draft candidate   1, pos   3:      9 (   0.001) '*'
[0m[34m0.56.352.385[0m [33mD  - seq_id 0, draft candidate   2, pos   3:    332 (   0.000) '**'
[0m[34m0.56.352.386[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 18, call_count = 1, gen = 4
[0m[34m0.56.355.729[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=90700, #tokens=18, #draft=4, pos_next=18
[0m[34m0.56.355.844[0m [33mD srv  update_slots: decoding batch, n_tokens = 5
[0m[34m0.56.355.846[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m0.56.355.846[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m0.56.355.848[0m [33mD set_embeddings: value = 0
[0m[34m0.56.356.495[0m [33mD output_reserve: reallocating output buffer from size 40.95 MiB to 44.74 MiB
[0m[34m0.56.368.809[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=5, n_outputs=5)
[34m0.56.382.479[0m [32mI [0m[MTP-DIAG] graph build time: 13.093 ms
[34m0.56.384.272[0m [32mI [0m[MTP-DIAG] graph alloc time: 1.791 ms
[34m0.56.384.367[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.094 ms, reused=1
[34m0.56.408.224[0m [32mI [0m[MTP-DIAG] graph compute time: 23.854 ms
[34m0.57.442.759[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=5, n_outputs=0)
[34m0.57.442.848[0m [32mI [0m[MTP-DIAG] graph build time: 0.046 ms
[34m0.57.442.879[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.030 ms
[34m0.57.443.205[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.325 ms, reused=1
[34m0.57.557.347[0m [32mI [0m[MTP-DIAG] graph compute time: 114.137 ms
[34m1.00.539.562[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=13, ids.size=5, n_draft=4
[0m[34m1.00.542.172[0m [33mD res          send: sending result for task id = 0
[0m[34m1.00.542.174[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.00.542.179[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 2, n_remaining = 14, next token:  8340 ' Process'
[0m[34m1.00.542.179[0m [33mD res          send: sending result for task id = 0
[0m[34m1.00.542.180[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.00.542.181[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 3, n_remaining = 13, next token:    25 ':'
[0m[34m1.00.542.228[0m [33mD res          send: sending result for task id = 0
[0m[34m1.00.542.228[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.00.542.228[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 4, n_remaining = 12, next token:   271 '

'
[0m[34m1.00.542.273[0m [33mD res          send: sending result for task id = 0
[0m[34m1.00.542.273[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.00.542.273[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 5, n_remaining = 11, next token:    16 '1'
[0m[34m1.00.542.318[0m [33mD res          send: sending result for task id = 0
[0m[34m1.00.542.319[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.00.542.319[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 6, n_remaining = 10, next token:    13 '.'
[0m[34m1.00.542.319[0m [33mD slot update_slots: id  0 | task 0 | accepted 4/4 draft tokens, new n_tokens = 23
[0m[34m1.00.542.319[0m [33mD srv  update_slots: run slots completed
[0m[34m1.00.542.375[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.00.542.376[0m [33mD que    start_loop: processing new tasks
[0m[34m1.00.542.519[0m [33mD que    start_loop: processing task, id = 3
[0m[34m1.00.542.521[0m [33mD que    start_loop: update slots
[0m[34m1.00.542.521[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.00.542.523[0m [33mD que          post: new task, id = 4, front = 0
[0m[34m1.00.542.697[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 9
[0m[34m1.00.542.747[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.00.542.856[0m [32mI [0m[MTP-DIAG] graph build time: 0.042 ms
[34m1.00.542.885[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.029 ms
[34m1.00.542.896[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.010 ms, reused=1
[34m1.00.544.602[0m [32mI [0m[MTP-DIAG] graph compute time: 1.705 ms
[34m1.00.558.257[0m [33mD  - seq_id 0, draft candidate   0, pos   0:    220 (   1.000) ' '
[0m[34m1.00.558.330[0m [33mD  - seq_id 0, draft candidate   1, pos   0:    401 (   0.000) ' de'
[0m[34m1.00.558.330[0m [33mD  - seq_id 0, draft candidate   2, pos   0:    198 (   0.000) '
'
[0m[34m1.00.558.359[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 4)
[34m1.00.558.367[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.008 ms, reused=1
[34m1.00.558.740[0m [32mI [0m[MTP-DIAG] graph compute time: 0.373 ms
[34m1.00.561.796[0m [33mD  - seq_id 0, draft candidate   0, pos   1:   2972 (   0.997) ' **'
[0m[34m1.00.561.799[0m [33mD  - seq_id 0, draft candidate   1, pos   1:    348 (   0.002) ' *'
[0m[34m1.00.561.928[0m [33mD  - seq_id 0, draft candidate   2, pos   1:   1526 (   0.001) ' De'
[0m[34m1.00.561.949[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 5)
[34m1.00.561.953[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.004 ms, reused=1
[34m1.00.562.375[0m [32mI [0m[MTP-DIAG] graph compute time: 0.421 ms
[34m1.00.565.082[0m [33mD  - seq_id 0, draft candidate   0, pos   2:   1847 (   0.990) 'De'
[0m[34m1.00.565.173[0m [33mD  - seq_id 0, draft candidate   1, pos   2:   2014 (   0.009) 'An'
[0m[34m1.00.565.303[0m [33mD  - seq_id 0, draft candidate   2, pos   2:  27382 (   0.001) 'Ident'
[0m[34m1.00.565.316[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 6)
[34m1.00.565.320[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.003 ms, reused=1
[34m1.00.565.705[0m [32mI [0m[MTP-DIAG] graph compute time: 0.385 ms
[34m1.00.568.969[0m [33mD  - seq_id 0, draft candidate   0, pos   3:   7355 (   1.000) 'construct'
[0m[34m1.00.569.102[0m [33mD  - seq_id 0, draft candidate   1, pos   3:   6449 (   0.000) 'brief'
[0m[34m1.00.569.235[0m [33mD  - seq_id 0, draft candidate   2, pos   3:  84363 (   0.000) 'hydrate'
[0m[34m1.00.569.279[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 23, call_count = 2, gen = 4
[0m[34m1.00.569.414[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=13, #tokens=23, #draft=4, pos_next=23
[0m[34m1.00.569.416[0m [33mD srv  update_slots: decoding batch, n_tokens = 5
[0m[34m1.00.569.417[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.00.569.418[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.00.569.418[0m [33mD set_embeddings: value = 0
[0m[34m1.00.569.446[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 2)
[34m1.00.569.450[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.003 ms, reused=1
[34m1.00.580.269[0m [32mI [0m[MTP-DIAG] graph compute time: 10.817 ms
[34m1.01.601.194[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=5, n_outputs=0)
[34m1.01.601.258[0m [32mI [0m[MTP-DIAG] graph build time: 0.025 ms
[34m1.01.601.288[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.021 ms
[34m1.01.601.304[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.015 ms, reused=1
[34m1.01.714.541[0m [32mI [0m[MTP-DIAG] graph compute time: 113.232 ms
[34m1.04.677.742[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=279, ids.size=5, n_draft=4
[0m[34m1.04.678.231[0m [33mD res          send: sending result for task id = 0
[0m[34m1.04.678.290[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.04.678.295[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 7, n_remaining = 9, next token:   220 ' '
[0m[34m1.04.678.344[0m [33mD res          send: sending result for task id = 0
[0m[34m1.04.678.346[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.04.678.346[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 8, n_remaining = 8, next token:  2972 ' **'
[0m[34m1.04.678.348[0m [33mD res          send: sending result for task id = 0
[0m[34m1.04.678.348[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.04.678.348[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 9, n_remaining = 7, next token:  1847 'De'
[0m[34m1.04.678.395[0m [33mD res          send: sending result for task id = 0
[0m[34m1.04.678.396[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.04.678.396[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 10, n_remaining = 6, next token:  7355 'construct'
[0m[34m1.04.678.446[0m [33mD res          send: sending result for task id = 0
[0m[34m1.04.678.446[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.04.678.447[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 11, n_remaining = 5, next token:   279 ' the'
[0m[34m1.04.678.448[0m [33mD slot update_slots: id  0 | task 0 | accepted 4/4 draft tokens, new n_tokens = 28
[0m[34m1.04.678.506[0m [33mD srv  update_slots: run slots completed
[0m[34m1.04.678.509[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.04.678.510[0m [33mD que    start_loop: processing new tasks
[0m[34m1.04.679.030[0m [33mD que    start_loop: processing task, id = 4
[0m[34m1.04.679.033[0m [33mD que    start_loop: update slots
[0m[34m1.04.679.033[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.04.679.035[0m [33mD que          post: new task, id = 5, front = 0
[0m[34m1.04.679.630[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 4
[0m[34m1.04.680.092[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.04.680.235[0m [32mI [0m[MTP-DIAG] graph build time: 0.058 ms
[34m1.04.680.276[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.039 ms
[34m1.04.680.289[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.012 ms, reused=1
[34m1.04.682.637[0m [32mI [0m[MTP-DIAG] graph compute time: 2.341 ms
[34m1.04.700.662[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   1622 (   0.433) ' request'
[0m[34m1.04.700.795[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   1156 (   0.210) ' user'
[0m[34m1.04.700.883[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   3134 (   0.129) ' query'
[0m[34m1.04.700.923[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 7)
[34m1.04.700.930[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.006 ms, reused=1
[34m1.04.701.454[0m [32mI [0m[MTP-DIAG] graph compute time: 0.523 ms
[34m1.04.704.300[0m [33mD  - seq_id 0, draft candidate   0, pos   1:  64700 (   0.926) ':**'
[0m[34m1.04.704.388[0m [33mD  - seq_id 0, draft candidate   1, pos   1:  92217 (   0.074) '**:'
[0m[34m1.04.704.390[0m [33mD  - seq_id 0, draft candidate   2, pos   1:    332 (   0.000) '**'
[0m[34m1.04.704.412[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 8)
[34m1.04.704.419[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.005 ms, reused=1
[34m1.04.704.844[0m [32mI [0m[MTP-DIAG] graph compute time: 0.423 ms
[34m1.04.707.586[0m [33mD  - seq_id 0, draft candidate   0, pos   2:    198 (   0.656) '
'
[0m[34m1.04.707.588[0m [33mD  - seq_id 0, draft candidate   1, pos   2:    328 (   0.202) ' "'
[0m[34m1.04.707.684[0m [33mD  - seq_id 0, draft candidate   2, pos   2:    561 (   0.118) ' The'
[0m[34m1.04.707.702[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 9)
[34m1.04.707.757[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.004 ms, reused=1
[34m1.04.707.991[0m [32mI [0m[MTP-DIAG] graph compute time: 0.233 ms
[34m1.04.710.738[0m [33mD  - seq_id 0, draft candidate   0, pos   3:    262 (   0.988) '   '
[0m[34m1.04.710.739[0m [33mD  - seq_id 0, draft candidate   1, pos   3:    256 (   0.011) '  '
[0m[34m1.04.710.787[0m [33mD  - seq_id 0, draft candidate   2, pos   3:    760 (   0.000) 'The'
[0m[34m1.04.710.790[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 28, call_count = 3, gen = 4
[0m[34m1.04.710.916[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=279, #tokens=28, #draft=4, pos_next=28
[0m[34m1.04.710.919[0m [33mD srv  update_slots: decoding batch, n_tokens = 5
[0m[34m1.04.710.920[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.04.710.920[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.04.710.921[0m [33mD set_embeddings: value = 0
[0m[34m1.04.710.989[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 3)
[34m1.04.710.993[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.003 ms, reused=1
[34m1.04.722.019[0m [32mI [0m[MTP-DIAG] graph compute time: 11.023 ms
[34m1.10.066.350[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=5, n_outputs=0)
[34m1.10.066.531[0m [32mI [0m[MTP-DIAG] graph build time: 0.028 ms
[34m1.10.066.557[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.024 ms
[34m1.10.066.566[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.009 ms, reused=1
[34m1.10.179.971[0m [32mI [0m[MTP-DIAG] graph compute time: 113.400 ms
[34m1.13.138.176[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=561, ids.size=3, n_draft=4
[0m[34m1.13.138.448[0m [33mD res          send: sending result for task id = 0
[0m[34m1.13.138.450[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.13.138.453[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 12, n_remaining = 4, next token:  1622 ' request'
[0m[34m1.13.138.454[0m [33mD res          send: sending result for task id = 0
[0m[34m1.13.138.454[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.13.138.455[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 13, n_remaining = 3, next token: 64700 ':**'
[0m[34m1.13.138.458[0m [33mD res          send: sending result for task id = 0
[0m[34m1.13.138.463[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.13.138.464[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 14, n_remaining = 2, next token:   561 ' The'
[0m[34m1.13.141.307[0m [33mD slot update_slots: id  0 | task 0 | accepted 2/4 draft tokens, new n_tokens = 31
[0m[34m1.13.141.312[0m [33mD srv  update_slots: run slots completed
[0m[34m1.13.141.315[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.13.141.315[0m [33mD que    start_loop: processing new tasks
[0m[34m1.13.141.321[0m [33mD que    start_loop: processing task, id = 5
[0m[34m1.13.141.323[0m [33mD que    start_loop: update slots
[0m[34m1.13.141.324[0m [33mD srv  update_slots: posting NEXT_RESPONSE
[0m[34m1.13.141.326[0m [33mD que          post: new task, id = 6, front = 0
[0m[34m1.13.141.467[0m [33mD slot get_n_draft_: id  0 | task 0 | max possible draft: 1
[0m[34m1.13.142.426[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=1, n_outputs=1)
[34m1.13.142.534[0m [32mI [0m[MTP-DIAG] graph build time: 0.039 ms
[34m1.13.142.564[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.029 ms
[34m1.13.142.573[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.008 ms, reused=1
[34m1.13.144.422[0m [32mI [0m[MTP-DIAG] graph compute time: 1.846 ms
[34m1.13.159.408[0m [33mD  - seq_id 0, draft candidate   0, pos   0:   1156 (   1.000) ' user'
[0m[34m1.13.159.584[0m [33mD  - seq_id 0, draft candidate   1, pos   0:   6007 (   0.000) ' core'
[0m[34m1.13.159.627[0m [33mD  - seq_id 0, draft candidate   2, pos   0:   8282 (   0.000) ' topic'
[0m[34m1.13.159.659[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 10)
[34m1.13.159.667[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.007 ms, reused=1
[34m1.13.160.080[0m [32mI [0m[MTP-DIAG] graph compute time: 0.412 ms
[34m1.13.162.889[0m [33mD  - seq_id 0, draft candidate   0, pos   1:   6587 (   0.950) ' wants'
[0m[34m1.13.162.891[0m [33mD  - seq_id 0, draft candidate   1, pos   1:    369 (   0.027) ' is'
[0m[34m1.13.162.975[0m [33mD  - seq_id 0, draft candidate   2, pos   1:  16561 (   0.023) ' asks'
[0m[34m1.13.162.991[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 11)
[34m1.13.162.995[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.003 ms, reused=1
[34m1.13.163.363[0m [32mI [0m[MTP-DIAG] graph compute time: 0.367 ms
[34m1.13.166.070[0m [33mD  - seq_id 0, draft candidate   0, pos   2:    264 (   0.485) ' a'
[0m[34m1.13.166.074[0m [33mD  - seq_id 0, draft candidate   1, pos   2:    449 (   0.228) ' an'
[0m[34m1.13.166.074[0m [33mD  - seq_id 0, draft candidate   2, pos   2:    310 (   0.153) ' to'
[0m[34m1.13.166.085[0m [32mI [0m[MTP-DIAG] graph REUSED (total reused so far: 12)
[34m1.13.166.087[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.002 ms, reused=1
[34m1.13.166.294[0m [32mI [0m[MTP-DIAG] graph compute time: 0.206 ms
[34m1.13.169.056[0m [33mD  - seq_id 0, draft candidate   0, pos   3:    799 (   0.643) ' one'
[0m[34m1.13.169.206[0m [33mD  - seq_id 0, draft candidate   1, pos   3:   4145 (   0.094) ' simple'
[0m[34m1.13.169.208[0m [33mD  - seq_id 0, draft candidate   2, pos   3:   3074 (   0.063) ' single'
[0m[34m1.13.169.209[0m [33mD common_speculative_draft: truncating draft to 1 tokens
[0m[34m1.13.169.210[0m [33mD common_speculative_draft: called impl draft-mtp, hist size = 31, call_count = 4, gen = 1
[0m[34m1.13.169.335[0m [33mD slot update_batch: id  0 | task 0 | generate_draft: id=561, #tokens=31, #draft=1, pos_next=31
[0m[34m1.13.169.337[0m [33mD srv  update_slots: decoding batch, n_tokens = 2
[0m[34m1.13.169.338[0m [33mD set_adapters_lora: adapters = (nil)
[0m[34m1.13.169.338[0m [33mD adapters_lora_are_same: adapters = (nil)
[0m[34m1.13.169.339[0m [33mD set_embeddings: value = 0
[0m[34m1.13.169.355[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=2, n_outputs=2)
[34m1.13.169.914[0m [32mI [0m[MTP-DIAG] graph build time: 0.465 ms
[34m1.13.171.148[0m [32mI [0m[MTP-DIAG] graph alloc time: 1.232 ms
[34m1.13.171.153[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.004 ms, reused=1
[34m1.13.180.656[0m [32mI [0m[MTP-DIAG] graph compute time: 9.501 ms
[34m1.13.972.939[0m [32mI [0m[MTP-DIAG] graph REBUILD (ubatch.n_tokens=2, n_outputs=0)
[34m1.13.975.793[0m [32mI [0m[MTP-DIAG] graph build time: 0.028 ms
[34m1.13.975.820[0m [32mI [0m[MTP-DIAG] graph alloc time: 0.023 ms
[34m1.13.975.827[0m [32mI [0m[MTP-DIAG] graph set inputs time: 0.008 ms, reused=1
[34m1.14.089.098[0m [32mI [0m[MTP-DIAG] graph compute time: 113.265 ms
[34m1.17.049.193[0m [33mD slot update_slots: id  0 | task 0 | add accepted tokens: sampled=6587, ids.size=2, n_draft=1
[0m[34m1.17.049.461[0m [33mD res          send: sending result for task id = 0
[0m[34m1.17.049.462[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.17.049.465[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 15, n_remaining = 1, next token:  1156 ' user'
[0m[34m1.17.049.467[0m [33mD res          send: sending result for task id = 0
[0m[34m1.17.049.467[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.17.049.467[0m [33mD slot process_toke: id  0 | task 0 | stopped by limit, n_decoded = 16, n_predict = 16
[0m[34m1.17.049.468[0m [33mD slot process_toke: id  0 | task 0 | n_decoded = 16, n_remaining = 0, next token:  6587 ' wants'
[0m[34m1.17.049.476[0m [32mI [0mslot print_timing: id  0 | task 0 | prompt eval time =   15815.92 ms /    18 tokens (  878.66 ms per token,     1.14 tokens per second)
[34m1.17.049.478[0m [32mI [0mslot print_timing: id  0 | task 0 |        eval time =   20833.39 ms /    16 tokens ( 1302.09 ms per token,     0.77 tokens per second)
[34m1.17.049.488[0m [32mI [0mslot print_timing: id  0 | task 0 |       total time =   36649.31 ms /    34 tokens
[34m1.17.049.491[0m [32mI [0mslot print_timing: id  0 | task 0 |    graphs reused =          3
[34m1.17.049.492[0m [32mI [0mslot print_timing: id  0 | task 0 | draft acceptance = 0.84615 (   11 accepted /    13 generated)
[34m1.17.053.182[0m [32mI [0mstatistics        draft-mtp: #calls(b,g,a) =    1      4      4, #gen drafts =      4, #acc drafts =     4, #gen tokens =     13, #acc tokens =    11, dur(b,g,a) = 0.911, 219.928, 0.011 ms
[34m1.17.053.933[0m [33mD res          send: sending result for task id = 0
[0m[34m1.17.053.934[0m [33mD res          send: task id = 0 pushed to result queue
[0m[34m1.17.053.937[0m [32mI [0mslot      release: id  0 | task 0 | stop processing: n_tokens = 33, truncated = 0
[34m1.17.053.996[0m [33mD slot        reset: id  0 | task 0 | 
[0m[34m1.17.054.002[0m [33mD slot update_slots: id  0 | task -1 | accepted 1/1 draft tokens, new n_tokens = 33
[0m[34m1.17.054.003[0m [33mD srv  update_slots: run slots completed
[0m[34m1.17.054.004[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.17.054.005[0m [33mD que    start_loop: processing new tasks
[0m[34m1.17.054.008[0m [33mD que    start_loop: processing task, id = 6
[0m[34m1.17.054.009[0m [33mD que    start_loop: update slots
[0m[34m1.17.054.010[0m [32mI [0msrv  update_slots: all slots are idle
[34m1.17.054.095[0m [33mD que    start_loop: waiting for new tasks
[0m[34m1.17.054.107[0m [33mD Parsed message: {"role":"assistant","content":"","reasoning_content":"Thinking Process:\n\n1.  **Deconstruct the request:** The user wants"}
[0m[34m1.17.054.169[0m [33mD res  remove_waiti: remove task 0 from waiting list. current waiting = 1 (before remove)
[0m[34m1.17.054.310[0m [33mD srv          stop: all tasks already finished, no need to cancel
[0m[34m1.20.595.479[0m [33mD que    start_loop: processing new tasks
[0m[34m1.20.595.488[0m [33mD que    start_loop: terminate
[0m