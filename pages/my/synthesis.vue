<template>
	<view class="padding">
		<view @click="util.urlTo('synthesizer?id=' + item.id)" class="bg-white radius20 margin-bottom-sm" v-for="(item,index) in list" :key="index" style="padding: 37rpx 32rpx;">
			<view class="font30 text-bold">
				《{{item.goods_name}}》
			</view>
			<view class="flex align-center" style="margin-top: 50rpx;color: #666666;">
				<view class="flex-sub">
					合成进度 <span class="text-blue">{{item.user_count}}</span>/{{item.need_count}}
				</view>
				<view class="font26">
					截至时间：{{item.compound_time_text}}
				</view>
			</view>
		</view>
	</view>
	<!-- <view class="flex align-center justify-center font42 text-bold" style="height: 50vh;">
		暂未开放,敬请期待
	</view> -->
</template>

<script>
	export default {
		data() {
			return {
				id: '',
				list: []
			}
		},
		onShow() {
			this.getinfo();
		},
		methods: {
			getinfo(){
				this.util.request('goods/compound_list', {}).then(res => {
					this.list = res;
				})
			}
		}
	}
</script>

<style>
	page{
		background-color: #F7F7F7;
	}
</style>